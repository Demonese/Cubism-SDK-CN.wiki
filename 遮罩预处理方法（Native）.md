# 蒙版预处理方法（Native） 

\[更新日期：2019/09/03\] [日文原文](https://docs.live2d.com/cubism-sdk-manual/ow-sdk-mask-premake/?locale=ja)

\[翻译日期：2021/11/18\] 本文由 [璀境石](https://github.com/Demonese) 翻译

Live2D Cubism SDK for Native 采用“预处理”的方法，在模型绘制过程开始时将所有蒙版形状绘制到一个蒙版缓冲区，以保持智能手机上的绘图速度。 

在原理绘制方法中，每次绘制一个需要蒙版的 Drawable 时都会绘制蒙版形状（见图）。  
使用这种方法，每次 Drawable 需要蒙版时，都会发生切换渲染目标和清除缓冲区等相对昂贵的处理。  
因此，它可能会导致智能手机上的绘图速度下降。   

![原理绘制方法](https://docs.live2d.com/wp-content/uploads/2018/05/8e50dcc28b936e00087565a75b5e780c.png)

但是，仅仅提前准备蒙版需要多个蒙版缓冲区，这会给内存带来压力。  
为了解决这个问题，可以对一个蒙版缓冲区进行以下处理，以减少内存压力，将其视为正在同时使用的多个蒙版缓冲区。   

## 蒙版集成

由于所有蒙版都是预先生成的，因此接收相同蒙版指定的 Drawable 可以减少使用相同蒙版图像生成的张数。 

![集成前后](https://docs.live2d.com/wp-content/uploads/2018/05/a975a4adfa3fc83abe5b7777a689a7a5.png)

这个过程是在 CubismRenderer\_OpenGLES2::Initialize 函数调用中完成的。   
这是由 CubismClippingManager\_OpenGLES2::Initialize 函数完成的。   

```c++
void CubismClippingManager_OpenGLES2::Initialize(CubismModel& model, csmInt32 drawableCount, const csmInt32** drawableMasks, const csmInt32* drawableMaskCounts)
{
    // 注册所有使用裁剪蒙版的绘图对象
    // 裁剪蒙版通常仅限于几个
    for (csmInt32 i = 0; i < drawableCount; i++)
    {
        if (drawableMaskCounts[i] <= 0)
        {
            // 没有裁剪蒙版的美术网格（一般用不到）
            _clippingContextListForDraw.PushBack(NULL);
            continue;
        }

        // 检查它是否与现有的 ClipContext 相同 
        CubismClippingContext* cc = FindSameClip(drawableMasks[i], drawableMaskCounts[i]);
        if (cc == NULL)
        {
            // 如果相同的蒙版不存在则生成 
            cc = CSM_NEW CubismClippingContext(this, drawableMasks[i], drawableMaskCounts[i]);
            _clippingContextListForMask.PushBack(cc);
        }

        cc->AddClippedDrawable(i);

        _clippingContextListForDraw.PushBack(cc);
    }
}
```

> 译者注：其实就是合批渲染

## 按颜色信息分离

蒙版缓冲区是一个 RGBA 数组，就像普通的纹理缓冲区一样。  
普通蒙版仅使用其 A 通道来应用遮罩，而用不到 RGB 通道。  
因此，通过在 RGBA 中保存单独的遮罩数据，一个蒙版缓冲区可以作为四个蒙版缓冲区处理。   

![按颜色信息分离](https://docs.live2d.com/wp-content/uploads/2018/05/517548e3c24056d2d13cd23faf86db98.png)

> 译者注：其实就是把没用上的 RGB 通道也拿来存 A 通道

## 分割分离

当 4 个蒙版缓冲区还不够时，通过分割为 2 个分区、4 个分区和 9 个分区的蒙版缓冲区来增加蒙版数量。  
由于还有颜色信息的划分，因此可以容纳多达 36 个 4 x 9 的不同蒙版。   

![不同的分割方式](https://docs.live2d.com/wp-content/uploads/2018/05/e1c7fc87e3c9bb71be7a93a1b37e2cfc.png)

此外，为了防止蒙版图像被压坏，请使用应用蒙版的所有 Drawable 矩形绘制蒙版。  
因此，需要为使用的蒙版生成范围、蒙版和变换矩阵。   

![处理多分割蒙版](https://docs.live2d.com/wp-content/uploads/2018/05/2018-05-14_15h09_41-2.png)

### 检查矩形 

在蒙版生成的第一步中，对于每个蒙版，检查适合其应用的所有蒙版的矩形。 

```c++
void CubismClippingManager_OpenGLES2::CalcClippedDrawTotalBounds(CubismModel& model, CubismClippingContext* clippingContext)
{
    // 裁剪蒙版的整个矩形（要蒙版的绘制对象） 
    csmFloat32 clippedDrawTotalMinX = FLT_MAX, clippedDrawTotalMinY = FLT_MAX;
    csmFloat32 clippedDrawTotalMaxX = FLT_MIN, clippedDrawTotalMaxY = FLT_MIN;

    // 确定是否真的需要这个蒙版
    // 即使只有一个使用这种剪裁的“绘制对象”可用，也有必要生成一个蒙版。 

    const csmInt32 clippedDrawCount = clippingContext->_clippedDrawableIndexList->GetSize();
    for (csmInt32 clippedDrawableIndex = 0; clippedDrawableIndex < clippedDrawCount; clippedDrawableIndex++)
    {
        // 查找使用蒙版的绘制对象的绘制矩形 
        const csmInt32 drawableIndex = (*clippingContext->_clippedDrawableIndexList)[clippedDrawableIndex];

        const csmInt32 drawableVertexCount = model.GetDrawableVertexCount(drawableIndex);
        csmFloat32* drawableVertexes = const_cast<csmFloat32*>(model.GetDrawableVertices(drawableIndex));

        csmFloat32 minX = FLT_MAX, minY = FLT_MAX;
        csmFloat32 maxX = FLT_MIN, maxY = FLT_MIN;

        csmInt32 loop = drawableVertexCount * Constant::VertexStep;
        for (csmInt32 pi = Constant::VertexOffset; pi < loop; pi += Constant::VertexStep)
        {
            csmFloat32 x = drawableVertexes[pi];
            csmFloat32 y = drawableVertexes[pi + 1];
            if (x < minX) minX = x;
            if (x > maxX) maxX = x;
            if (y < minY) minY = y;
            if (y > maxY) maxY = y;
        }

        //
        if (minX == FLT_MAX) continue; // 没有得到任何有效的点，所以跳过它 

        // 反映到整个矩形 
        if (minX < clippedDrawTotalMinX) clippedDrawTotalMinX = minX;
        if (minY < clippedDrawTotalMinY) clippedDrawTotalMinY = minY;
        if (maxX > clippedDrawTotalMaxX) clippedDrawTotalMaxX = maxX;
        if (maxY > clippedDrawTotalMaxY) clippedDrawTotalMaxY = maxY;
    }
    if (clippedDrawTotalMinX == FLT_MAX)
    {
        clippingContext->_allClippedDrawRect->X = 0.0f;
        clippingContext->_allClippedDrawRect->Y = 0.0f;
        clippingContext->_allClippedDrawRect->Width = 0.0f;
        clippingContext->_allClippedDrawRect->Height = 0.0f;
        clippingContext->_isUsing = false;
    }
    else
    {
        clippingContext->_isUsing = true;
        csmFloat32 w = clippedDrawTotalMaxX - clippedDrawTotalMinX;
        csmFloat32 h = clippedDrawTotalMaxY - clippedDrawTotalMinY;
        clippingContext->_allClippedDrawRect->X = clippedDrawTotalMinX;
        clippingContext->_allClippedDrawRect->Y = clippedDrawTotalMinY;
        clippingContext->_allClippedDrawRect->Width = w;
        clippingContext->_allClippedDrawRect->Height = h;
    }
}
```

### 决定分离颜色和分割后的布局 

决定每个蒙版所属的蒙版缓冲区的颜色通道和分割位置。 

```c++
void CubismClippingManager_OpenGLES2::SetupLayoutBounds(csmInt32 usingClipCount) const
{
    // 尽可能使用一个 RenderTexture 布置蒙版 
    // 如果蒙版组数为 4 或更少，则为每个 RGBA 通道放置一个蒙版，如果为 5 到 6，则将 RGBA 放置为 2、2、1、1。 

    // 按顺序使用 RGBA
    const csmInt32 div = usingClipCount / ColorChannelCount; // 一个通道上放置的基本蒙版数 
    const csmInt32 mod = usingClipCount % ColorChannelCount; // 逐一分配给这个编号的通道 

    // 准备每个 RGBA 通道 (0:R , 1:G , 2:B, 3:A, )
    csmInt32 curClipIndex = 0; // 按顺序设置 

    for (csmInt32 channelNo = 0; channelNo < ColorChannelCount; channelNo++)
    {
        // 要在此通道上布局的编号 
        const csmInt32 layoutCount = div + (channelNo < mod ? 1 : 0);

        // 决定如何分割
        if (layoutCount == 0)
        {
            // 咩都没做 
        }
        else if (layoutCount == 1)
        {
            // 按原样使用
            CubismClippingContext* cc = _clippingContextListForMask[curClipIndex++];
            cc->_layoutChannelNo = channelNo;
            cc->_layoutBounds->X = 0.0f;
            cc->_layoutBounds->Y = 0.0f;
            cc->_layoutBounds->Width = 1.0f;
            cc->_layoutBounds->Height = 1.0f;
        }
        else if (layoutCount == 2)
        {
            for (csmInt32 i = 0; i < layoutCount; i++)
            {
                csmInt32 xpos = i % 2;

                CubismClippingContext* cc = _clippingContextListForMask[curClipIndex++];
                cc->_layoutChannelNo = channelNo;

                cc->_layoutBounds->X = xpos * 0.5f;
                cc->_layoutBounds->Y = 0.0f;
                cc->_layoutBounds->Width = 0.5f;
                cc->_layoutBounds->Height = 1.0f;
                // 将UV一分为二使用 
            }
        }
        else if (layoutCount <= 4)
        {
            // 分成4份使用 
            for (csmInt32 i = 0; i < layoutCount; i++)
            {
                csmInt32 xpos = i % 2;
                csmInt32 ypos = i / 2;

                CubismClippingContext* cc = _clippingContextListForMask[curClipIndex++];
                cc->_layoutChannelNo = channelNo;

                cc->_layoutBounds->X = xpos * 0.5f;
                cc->_layoutBounds->Y = ypos * 0.5f;
                cc->_layoutBounds->Width = 0.5f;
                cc->_layoutBounds->Height = 0.5f;
            }
        }
        else if (layoutCount <= 9)
        {
            // 分成9份使用 
            for (csmInt32 i = 0; i < layoutCount; i++)
            {
                csmInt32 xpos = i % 3;
                csmInt32 ypos = i / 3;

                CubismClippingContext* cc = _clippingContextListForMask[curClipIndex++];
                cc->_layoutChannelNo = channelNo;

                cc->_layoutBounds->X = xpos / 3.0f;
                cc->_layoutBounds->Y = ypos / 3.0f;
                cc->_layoutBounds->Width = 1.0f / 3.0f;
                cc->_layoutBounds->Height = 1.0f / 3.0f;
            }
        }
        else
        {
            CubismLogError("not supported mask count : %d", layoutCount);
        }
    }
}
```

### 蒙版绘制，生成蒙版使用的矩阵 

根据绘制前检查的矩形范围和所在位置，准备用于生成蒙版和蒙版使用的变换矩阵。 

```c++
// --- 实际画一个蒙版  ---
CubismClippingContext* clipContext = _clippingContextListForMask[clipIndex];
csmRectF* allClippedDrawRect = clipContext->_allClippedDrawRect; // 使用此蒙版在所有绘图对象的逻辑坐标上的封闭矩形 
csmRectF* layoutBoundsOnTex01 = clipContext->_layoutBounds; // 把蒙版放在这里 

// 在模型坐标上使用具有适当边距的矩形 
csmFloat32 MARGIN = 0.05f;
_tmpBoundsOnModel.SetRect(allClippedDrawRect);
_tmpBoundsOnModel.Expand(allClippedDrawRect->Width * MARGIN, allClippedDrawRect->Height * MARGIN);
//########## 本来，不需要使用整个分配的区域，所需的最小大小就可以了。 
// 译者注：弄个包围盒

// 找到着色器的公式，不考虑旋转时如下 
// movePeriod' = movePeriod * scaleX + offX		  [[ movePeriod' = (movePeriod - tmpBoundsOnModel.movePeriod)*scale + layoutBoundsOnTex01.movePeriod ]]
csmFloat32 scaleX = layoutBoundsOnTex01->Width / _tmpBoundsOnModel.Width;
csmFloat32 scaleY = layoutBoundsOnTex01->Height / _tmpBoundsOnModel.Height;

// 查找生成蒙版时要使用的矩阵 
{
    // 找到传递给着色器的矩阵 <<<<<<<<<<<<<<<<<<<<<<<< 需要优化（逆序计算来简化） 
    _tmpMatrix.LoadIdentity();
    {
        // 将 Layout0..1 转换为 -1..1 
        _tmpMatrix.TranslateRelative(-1.0f, -1.0f);
        _tmpMatrix.ScaleRelative(2.0f, 2.0f);
    }
    {
        // 视图转到 Layout0..1
        _tmpMatrix.TranslateRelative(layoutBoundsOnTex01->X, layoutBoundsOnTex01->Y); //new = [translate]
        _tmpMatrix.ScaleRelative(scaleX, scaleY); //new = [translate][scale]
        _tmpMatrix.TranslateRelative(-_tmpBoundsOnModel.X, -_tmpBoundsOnModel.Y);
        //new = [translate][scale][translate]
    }
    // tmpMatrixForMask 是计算结果
    _tmpMatrixForMask.SetMatrix(_tmpMatrix.GetArray());
}

//--------- 在绘制时计算蒙版参考矩阵 
{
    // 找到传递给着色器的矩阵 <<<<<<<<<<<<<<<<<<<<<<<< 需要优化（逆序计算来简化） 
    _tmpMatrix.LoadIdentity();
    {
        _tmpMatrix.TranslateRelative(layoutBoundsOnTex01->X, layoutBoundsOnTex01->Y); //new = [translate]
        _tmpMatrix.ScaleRelative(scaleX, scaleY); //new = [translate][scale]
        _tmpMatrix.TranslateRelative(-_tmpBoundsOnModel.X, -_tmpBoundsOnModel.Y);
        //new = [translate][scale][translate]
    }

    _tmpMatrixForDraw.SetMatrix(_tmpMatrix.GetArray());
}

clipContext->_matrixForMask.SetMatrix(_tmpMatrixForMask.GetArray());

clipContext->_matrixForDraw.SetMatrix(_tmpMatrixForDraw.GetArray());
```

## 蒙版缓冲区的动态调整大小 

![动态调整大小](https://docs.live2d.com/wp-content/uploads/2018/05/maskbuffersize.gif)

GLES2 渲染器提供了一个 API 来在运行时调整蒙版缓冲区的大小。  
目前，蒙版缓冲区的大小设置为 256 x 256（像素）作为初始值，但如果要将蒙版生成区域分割成9张，在 85 x 85（像素）的矩形区域中绘制的蒙版形状进一步放大，用作裁剪区域。  
结果，裁剪结果的边缘变得糊上加糊。  
我们提供了一个 API，可以在程序执行时更改蒙版缓冲区的大小，作为对此的解决方案。   

例如，通过将蒙版缓冲区的大小从 256 x 256 设置为 1024 x 1024，如果将蒙版生成区域分割成9张，就可以在 341 x 341 的矩形区域内绘制蒙版形状。  
您还可以放大并将其用作裁剪区域，以消除裁剪结果边缘的模糊和渗色。   

* 增加蒙版缓冲区的大小⇒ 要处理的像素数增加，速度会变慢，但绘制结果会很漂亮。  
* 减小蒙版缓冲区的大小⇒ 由于减少了要处理的像素数，速度会更快，但绘制结果会很拉。   

```c++
void CubismRenderer_OpenGLES2::SetClippingMaskBufferSize(csmInt32 size)
{
    // 销毁并重新创建实例以调整 FrameBuffer 的大小 
    CSM_DELETE_SELF(CubismClippingManager_OpenGLES2, _clippingManager);

    _clippingManager = CSM_NEW CubismClippingManager_OpenGLES2();

    _clippingManager->SetClippingMaskBufferSize(size);

    _clippingManager->Initialize(
        *GetModel(),
        GetModel()->GetDrawableCount(),
        GetModel()->GetDrawableMasks(),
        GetModel()->GetDrawableMaskCounts()
    );
}
```

## 预处理方法可以提高性能的原因 

作为移动端特有的情况，对于 GPU 的 Clear 指令和渲染目标切换指令的处理成本可能高于其他指令。  
当使用原理方法绘制时，这些昂贵的指令被执行的次数与需要蒙版的 Drawable 的数量一样多。  
但是，在预处理方法的情况下，可以减少这些指令的执行次数，这有望提高在智能手机等上的性能。   

为了真正理解效果，我们来衡量一下渲染中每个处理单元的时间成本。  
作为测量方法，请检查如下所示的源代码。 为每个构建单独测量层。  
此外，要测试的模型是 Haru 集成的。  
我们准备了两种类型的 Android 设备和一种类型的 Windows 设备进行测量。  
测量是通过 Android 端的 clock_gettime 函数和 Windows 端的 QueryPerformanceCounter 函数将结果缓存到数组中并计算平均值。  

### 裁剪蒙版生成器（第 1 层） 

```c++
void CubismClippingManager_OpenGLES2::SetupClippingContext(CubismModel& model, CubismRenderer_OpenGLES2* renderer)
{
  ・
  ・
  ・
        {	//　★渲染目标切换的测量 
            P_TIME1(ProcessingTime cl(s_switch);)
            // ---------- 蒙版绘制过程 -----------
            // 激活蒙版的 RenderTexture
            glBindFramebuffer(GL_FRAMEBUFFER, _maskRenderTexture);
        }

        {	//　★缓冲区清除的测量（填充过程） 
            P_TIME1(ProcessingTime cl(s_clear);)
            // 清除蒙版
            // （暂定）1为无效（未绘制）区域，0为有效（绘制）区域。 （着色器中的 Cd * Cs 通过乘以接近 0 的值来制作蒙版。乘以 1 时，什么都不会发生） 
            glClearColor(1.0f, 1.0f, 1.0f, 1.0f);
            glClear(GL_COLOR_BUFFER_BIT);
        }
　・
　・
　・
        {	//　★渲染目标切换的测量2
            P_TIME1(ProcessingTime cl(s_switch);)
            // --- 后处理 ---
            glBindFramebuffer(GL_FRAMEBUFFER, oldFBO); // 还原渲染目标
        }
  ・
  ・
  ・
}
```

CubismClippingManager\_OpenGLES2::SetupClippingContext 测量切换渲染目标和填充的时间。 

### 模型整体绘制（混合层1和2） 

```c++
void CubismRenderer_OpenGLES2::DoDrawModel()
{
  
  
    {	//　★整个蒙版缓冲区生成的测量 
        P_TIME2(ProcessingTime makemask(s_maskmake);)
        if (_clippingManager != NULL)
        {
            PreDraw();
            _clippingManager->SetupClippingContext(*GetModel(), this);
        }
    }

    {　//　★渲染预处理的测量
        P_TIME1(ProcessingTime makemask(s_predraw);)
        // 请注意，即使在上面裁剪过程中，PreDraw 也会被调用一次！！ 
        // 译者注：反正就是一定会调用一次
        PreDraw();
    }


    const csmInt32 drawableCount = GetModel()->GetDrawableCount();
    const csmInt32* renderOrder = GetModel()->GetDrawableRenderOrders();
  
  
    {　//　★测量排序时间 
        P_TIME1(ProcessingTime makemask(s_sort);)
        // 按绘制顺序对索引进行排序 
        for (csmInt32 i = 0; i < drawableCount; ++i)
        {
            const csmInt32 order = renderOrder[i];
            _sortedDrawableIndexList[order] = i;
        }
    }

    {　//　★测量除蒙版以外的绘图时间 
        P_TIME2(ProcessingTime makemask(s_draw);)
        // 绘制
        for (csmInt32 i = 0; i < drawableCount; ++i)
        {
            const csmInt32 drawableIndex = _sortedDrawableIndexList[i];

            // 设置裁剪蒙版 
            SetClippingContextBufferForDraw((_clippingManager != NULL)
                ? (*_clippingManager->GetClippingContextListForDraw())[drawableIndex]
                : NULL);

            IsCulling(GetModel()->GetDrawableCulling(drawableIndex) != 0);

            DrawMesh(
                GetModel()->GetDrawableTextureIndices(drawableIndex),
                GetModel()->GetDrawableVertexIndexCount(drawableIndex),
                GetModel()->GetDrawableVertexCount(drawableIndex),
                const_cast<csmUint16*>(GetModel()->GetDrawableVertexIndices(drawableIndex)),
                const_cast<csmFloat32*>(GetModel()->GetDrawableVertices(drawableIndex)),
                reinterpret_cast<csmFloat32*>(const_cast<Core::csmVector2*>(GetModel()->GetDrawableVertexUvs(drawableIndex))),
                GetModel()->GetDrawableOpacity(drawableIndex),
                GetModel()->GetDrawableBlendMode(drawableIndex)
            );
        }
    }

    {　//　★测量渲染后处理
        P_TIME1(ProcessingTime makemask(s_post);)
        //
        PostDraw();
    }
}
```

测量绘图前、排序和绘图后处理。   
它也是通过划分图层在蒙版生成和其他绘图的大纲中测量的。   

### 网格绘制（第 1 层） 

```c++
void CubismRenderer_OpenGLES2::DrawMesh(csmInt32 textureNo, csmInt32 indexCount, csmInt32 vertexCount
                                        , csmUint16* indexArray, csmFloat32* vertexArray, csmFloat32* uvArray
                                        , csmFloat32 opacity, CubismBlendMode colorBlendMode)
{
　・
　・
　・
    {　//　★测量 shader 中数据的设定时间 
        P_TIME1(ProcessingTime sharder(s_sharder);)
        CubismShader_OpenGLES2::GetInstance()->SetupShaderProgram(
            this, drawTextureId, vertexCount, vertexArray, uvArray
            , opacity, colorBlendMode, modelColorRGBA, IsPremultipliedAlpha()
            , GetMvpMatrix()
        );
    }

    {　//　★单个绘图命令的用时测量 
        P_TIME1(ProcessingTime gldraw(s_gldraw);)
        // ポリゴンメッシュを描画する
        glDrawElements(GL_TRIANGLES, indexCount, GL_UNSIGNED_SHORT, indexArray);
    }

    // 后处理
    glUseProgram(0);
    SetClippingContextBufferForDraw(NULL);
    SetClippingContextBufferForMask(NULL);
}

```

CubismRenderer_OpenGLES2::DrawMesh 测量着色器的设置时间和单次绘图指令的时间。 

### 第 3 层 

```c++
void LAppModel::Update()
{
    {
        P_TIME3(ProcessingTime up(s_paramup);)
        const csmFloat32 deltaTimeSeconds = LAppPal::GetDeltaTime();
        _userTimeSeconds += deltaTimeSeconds;
      ・
      ・
      ・
        // 姿势设置 
        if (_pose != NULL)
        {
            _pose->UpdateParameters(_model, deltaTimeSeconds);
        }
    }
    {
        P_TIME3(ProcessingTime ren(s_modelup);)

        _model->Update();

    }
}
```

```c++
void LAppModel::Draw(CubismMatrix44& matrix)
{
    P_TIME3(ProcessingTime ren(s_rendering);)

    matrix.MultiplyByMatrix(_modelMatrix);

    GetRenderer<Rendering::CubismRenderer_OpenGLES2>()->SetMvpMatrix(&matrix);

    DoDraw();
}
```

更新流程概述   
我们把它分为三个部分：参数计算、模型更新和渲染。   

### 结果 

|               |Android1   |Android2   |Winpc1   |
|---------------|-----------|-----------|---------|
|L1clear        |1781.20    |218.80     |26.80    |
|L1gldraw       |45.47      |51.63      |10.58    |
|L1sharder      |12.31      |9.34       |5.37     |
|L1post         |1.50       |1.00       |0.10     |
|L1switch       |10.70      |56.30      |7.80     |
|L1predraw      |15.90      |8.20       |2.20     |
|L1sort         |7.60       |7.00       |0.60     |
|L2MaskMake     |2686.80    |1357.60    |318.50   |
|L2draw         |4004.10    |4013.20    |1217.00  |
|L3paramupdate  |392.00     |375.40     |89.70    |
|L3modelupdate  |1357.50    |1410.90    |1070.40  |
|L3rendering    |6715.70    |5233.70    |1892.00  |

> 译者注：Markdown 加表格颜色有点麻烦，请去原文看吧（摊手）

上表显示了上图所示部分的执行时间。  
可以看到 Clear 在移动端的开销比较大，切换渲染目标比其他指令重。  
这个繁重的指令运行与原理上绘制时需要的蒙版一样多的 Drawable。  
由于该计算只能进行一次，因此可以预期智能手机等的性能改进。   

## 将蒙版处理切换为高清方式 

如上所述，每次绘制时生成蒙版的方法会影响低性能终端的性能。

但是，当画面质量比运行时的性能更重要时，这种方法更适合，例如当最终输出为视频时。

在 2018/12/20 之后的SDK中，可以将蒙版处理切换为高清方式。  
要切换到高清方法，请将 true 传递给以下 API。   

```c++
CubismRenderer::UseHighPrecisionMask(true);
```
