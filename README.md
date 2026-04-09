# Compressed-Video-Dataset-Construction
Collect 5000+ compressed videos using HEVC/VVC codecs
# 整体流程说明

## 1. 数据集下载与收集

首先下载和收集的数据集位置在：

```bash
/data3/renyulin/MoE-DiffIR/Current_Selected_datasets_5s_PythonOnly
```

这里保存的是当前已经整理好的数据集。原始数据目前已经统一处理并保存为 **5s** 的形式。

---

## 2. 数据集筛选与分析可视化

筛选代码位置在：

```bash
/data4/renyulin/selection
```

该目录中包含：

- 五个数据集的筛选代码
- 数据集的分析与可视化代码

也就是说，数据集的筛选、统计分析和可视化工作都在这个目录下完成。

---

## 3. 转换为 MP4 / YUV

用于将原始收集的数据进一步保存为 YUV 的代码在：

```bash
/data4/renyulin/gpu_mp4_2_yuv.py
```

这个脚本的作用是将原来收集的数据集保存为 YUV 格式，方便后续进行 HM、VTM 等压缩实验。

说明：

- 原始数据已经提前处理成 **5s** 视频
- 最开始将原始数据保存成 5s 的代码目前已经找不到了
- 当前保留下来的流程中，主要使用这个脚本将数据转为 YUV，便于后续压缩

---

## 4. VTM 压缩流程

VTM 压缩分为两步：

### 4.1 生成编码命令

脚本位置：

```bash
/data4/renyulin/vtm_generated.py
```

该脚本用于生成每个视频在不同码率下对应的编码命令。

### 4.2 执行编码

脚本位置：

```bash
/data4/renyulin/run_vtm.sh
```

该脚本用于实际启动 VTM 编码流程。

---

## 5. HM 压缩流程

HM 压缩流程与 VTM 类似，也分为两步：

### 5.1 生成编码命令

脚本位置：

```bash
/data4/renyulin/hm_generated.py
```

### 5.2 执行编码

脚本位置：

```bash
/data4/renyulin/run_hm.sh
```

该脚本用于实际启动 HM 编码流程。

---

## 6. 压缩结果说明

在 HM / VTM 压缩过程中，会生成 `.bin` 文件。

因为 `.bin` 文件会占用较多存储空间，所以在实验过程中会及时删除部分 `.bin` 文件以减少内存和磁盘占用。因此最后保留下来的主要是 **码流形式** 的结果。

---

## 7. 解码为 PNG

最后将码流解码为 PNG，使用的脚本是：

```bash
/data4/renyulin/run_decoder_bin.sh
```

该脚本用于将压缩后的码流进一步解码为 PNG 图像，便于后续结果分析与对比。

---

## 8. 整体流程总结

整个流程如下：

1. 下载并收集数据集  
   路径：
   ```bash
   /data3/renyulin/MoE-DiffIR/Current_Selected_datasets_5s_PythonOnly
   ```

2. 对五个数据集进行筛选，并完成分析和可视化  
   路径：
   ```bash
   /data4/renyulin/selection
   ```

3. 将数据转换并保存为 YUV，方便后续压缩  
   脚本：
   ```bash
   /data4/renyulin/gpu_mp4_2_yuv.py
   ```

4. 进行 VTM 压缩  
   - 生成编码命令：
     ```bash
     /data4/renyulin/vtm_generated.py
     ```
   - 执行编码：
     ```bash
     /data4/renyulin/run_vtm.sh
     ```

5. 进行 HM 压缩  
   - 生成编码命令：
     ```bash
     /data4/renyulin/hm_generated.py
     ```
   - 执行编码：
     ```bash
     /data4/renyulin/run_hm.sh
     ```

6. 在压缩过程中及时删除部分 `.bin` 文件以减少存储占用，最终主要保留码流结果

7. 将码流解码为 PNG  
   脚本：
   ```bash
   /data4/renyulin/run_decoder_bin.sh
   ```

---

## 9. 备注

- 当前流程文档主要记录从数据集收集、筛选、格式转换，到 HM/VTM 压缩以及最终解码的完整过程
- 原始数据裁剪并保存为 5s 的脚本目前已经找不到，因此这里没有包含那部分代码
- 当前保留下来的代码已经可以覆盖后续筛选、压缩和解码的主要实验流程
