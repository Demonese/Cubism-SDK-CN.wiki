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
因此，需要使用蒙版生成范围、蒙版和矩阵。   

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