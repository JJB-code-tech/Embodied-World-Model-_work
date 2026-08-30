# ASC26 课后作业‑大题 UnifoLM‑WMA‑0 基线复现与性能分析
姓名：吉延生
年级专业：计算机科学与技术专业 254
对应题目：UnifoLM‑WMA‑0 基线推理、性能分析与单点优化
运行环境：Google Colab 免费版，分配GPU:T4，显存16GB；Conda wma_env虚拟环境；系统Ubuntu；非付费资源。
完成情况：
✅完成：项目代码下载、conda虚拟环境搭建、系统工具ffmpeg/git安装、模型权重文件准备；阅读脚本帮助文档，修正命令行参数错误、yaml配置路径错误；定位脚本真实可用参数；多次调整参数尝试Baseline基线推理。
❌未完成完整推理：受限于Colab‑T4 16GB显存上限，多次降低分辨率、生成视频帧数、采样步数，程序仍然触发OOM‑Killed（exit code 137），进程被系统终止。无法获取输出视频、推理耗时、GPU利用率、PSNR指标。
复现方式：
1. 将项目代码、模型权重、prompt数据集上传至Colab运行环境
2. 创建conda虚拟环境wma_env，配置CUDA、ffmpeg等系统与python依赖。
3. 激活环境，切换项目根目录，执行推理命令：
python scripts/evaluation/base_model_inference.py \
--seed 123 \
--ckpt_path /content/UnifoLM‑WMA‑0‑Dual \
--config configs/inference/base_model_inference.yaml \
--savedir /content/result_baseline/testing/unitree_z1_stackbox \
--prompt_dir /content/unitree_z1_stackbox \
--bs 1 \
--height 256 \
--width 256 \
--unconditional_guidance_scale 1.0 \
--ddim_steps 20 \
--ddim_eta 1.0 \
--video_length 4 \
--timestep_spacing uniform_trailing \
--guidance_rescale 0.7

排错日志：完整运行记录保存在 `wma_experiment.ipynb`
