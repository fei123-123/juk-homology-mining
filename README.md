[Uploading README.md…]()
# Juk 抗巨型噬菌体系统同源挖掘复现与稳健性检验

> 大数据技术基础课程大作业 · 配套源代码
> 复现对象：Li Y, Guan L, Becher I, et al. *Jumbo phage killer immune system targets early infection of nucleus-forming phages*. **Cell**, 2025, 188(8): 2127-2140.e21.

本项目实现论文中 **JukA 同源序列挖掘** 的生物信息学分析流程：用 Hadoop MapReduce 并行完成基因组六框翻译与同源检索，再用 Kmeans 聚类对 Juk 家族做亚型划分与稳健性检验。

---

## 一、目录结构

```
juk-homology-mining/
├── README.md                      # 本文件
├── requirements.txt               # Python 依赖
├── .gitignore
├── data/
│   ├── seeds/                     # 种子序列（jukA/jukB/gp241，FASTA）
│   ├── genomes/genomes.fna        # 示例基因组（本地演示用）
│   └── homolog_features.csv       # 同源特征矩阵（由脚本生成）
├── src/
│   ├── mapreduce/                 # Hadoop 程序（Java）
│   │   ├── SixFrameMapper.java    #   Map：六框翻译，发射 (基因组ID, 蛋白)
│   │   ├── HomologyReducer.java   #   Reduce：BLASTP 阈值过滤
│   │   └── HomologyDriver.java    #   主程序/任务提交
│   ├── python/                    # 本地分析脚本
│   │   ├── generate_dataset.py    #   生成示例特征数据
│   │   ├── kmeans_subtype.py      #   Kmeans 聚类 + 作图
│   │   └── distribution_and_threshold.py  # 门分布 + 阈值扰动
│   └── r/
│       └── kmeans_subtype.R       # R 版聚类（可选）
├── scripts/
│   ├── run_all.py                 # 一键运行全部 Python 分析
│   └── run_hadoop.sh              # Hadoop 集群提交示例
├── results/                       # 运行结果
│   ├── subtype_summary.csv        #   亚型特征（对应论文表 4）
│   ├── phylum_distribution.csv    #   门水平分布（对应表 3）
│   ├── threshold_perturbation.csv #   阈值扰动（对应表 5）
│   ├── figures/                   #   矢量图 A1 / A2 / A3 / A4
│   │   ├── fig_A1_mechanism       #   图 A1：Juk 识别 gp241 机制示意
│   │   ├── fig_A2_flow            #   图 A2：Hadoop 两阶段分析流程
│   │   ├── fig_A3_scatter         #   图 A3：Kmeans 聚类散点
│   │   └── fig_A4_silhouette      #   图 A4：轮廓系数随 k 变化
└── docs/                          # 补充说明
```

---

## 二、环境要求

- **本地分析**：Python 3.8+，依赖见 `requirements.txt`
  ```bash
  pip install -r requirements.txt
  ```
- **Hadoop 集群**（可选，用于真实并行检索）：Hadoop 2.x/3.x、JDK 8+、BLAST+、MAFFT、IQ-TREE

---

## 三、快速开始（本地，推荐先用这个跑通）

```bash
# 安装依赖
pip install -r requirements.txt

# 一键运行：生成数据 -> Kmeans 聚类 -> 统计与作图
python scripts/run_all.py
```

运行后 `results/` 下会出现全部结果，`results/figures/` 下有四张矢量图（SVG，可无损放大）。其中图 A1、图 A2 为论文示意图（随仓库提供），图 A3、图 A4 由 `kmeans_subtype.py` 自动生成。

单独运行某一步：
```bash
python src/python/generate_dataset.py
python src/python/kmeans_subtype.py
python src/python/distribution_and_threshold.py
```

若偏好 R：
```bash
Rscript src/r/kmeans_subtype.R
```

---

## 四、Hadoop 集群运行（真实并行检索）

先在 `feifei` 主系统用 Eclipse 编写调试 Mapper/Reducer，打包为 jar，再传到 hadoop 系统提交。

### 1. 编译打包

Eclipse：新建 Java 项目，导入 `src/mapreduce/*.java`，添加 Hadoop 依赖库，导出为 `juk-homology.jar`。

或命令行：
```bash
javac -cp "$HADOOP_HOME/share/hadoop/mapreduce/*:$HADOOP_HOME/share/hadoop/common/*" \
      -d classes src/mapreduce/*.java
jar cf juk-homology.jar -C classes .
```

### 2. 提交任务

```bash
bash scripts/run_hadoop.sh
```

或手动：
```bash
hdfs dfs -mkdir -p /user/$USER/juk/genomes
hdfs dfs -put data/genomes/genomes.fna /user/$USER/juk/genomes/
hdfs dfs -put data/seeds/jukA.fasta /user/$USER/juk/genomes/

hadoop jar juk-homology.jar juk.mapreduce.HomologyDriver \
    /user/$USER/juk/genomes /user/$USER/juk/out 1e-5 30 70
```

三个阈值参数依次为 **E 值上限、一致性下限(%)、覆盖度下限(%)**，默认 `1e-5 30 70`。

### 3. 阈值扰动检验（对应论文 3.6）

改变阈值参数重复提交即可，无需重新翻译或建库：
```bash
# 三项同时放宽
hadoop jar juk-homology.jar juk.mapreduce.HomologyDriver <in> <out_relax> 1e-3 25 60
# 三项同时收紧
hadoop jar juk-homology.jar juk.mapreduce.HomologyDriver <in> <out_strict> 1e-6 40 80
```

### 4. 取回结果

```bash
hdfs dfs -get /user/$USER/juk/out/part-r-* results/hdfs_hits.tsv
```

---

## 五、结果说明

| 输出文件 | 对应论文位置 | 说明 |
|---|---|---|
| `subtype_summary.csv` | 表 4 | 三个亚型（S1 经典双组分 / S2 效应器融合 / S3 孤儿感应）的规模与特征均值 |
| `phylum_distribution.csv` | 表 3 | 186 条同源命中的门水平分布 |
| `threshold_perturbation.csv` | 表 5 | 不同阈值下的命中数 |
| `figures/fig_A1_mechanism.svg` | 图 A1 | Juk 系统识别 gp241 并破坏 EPI 囊泡的作用机制示意 |
| `figures/fig_A2_flow.svg` | 图 A2 | 基于 Hadoop 的两阶段分析流程 |
| `figures/fig_A3_scatter.svg` | 图 A3 | 疏水性—等电点特征空间 Kmeans 聚类（k=3） |
| `figures/fig_A4_silhouette.svg` | 图 A4 | 轮廓系数随 k 的变化，k=3 最优 |

核心结论：k=3 时轮廓系数最高（约 0.64），186 条同源序列分为 121/38/27 三个亚型，其中 S3 孤儿感应型缺少邻近效应器与 gp241 结合界面关键残基，提示不能全部计入功能性防御系统。

---

## 六、关于示例数据

仓库 `data/genomes/genomes.fna` 与 `data/homolog_features.csv` 为**结构化的示例数据**（固定随机种子生成，规模与论文一致：186 条、四门、三亚型），目的是让分析流程在本地即可完整复现、便于检查代码逻辑。

若要复现真实结果，请将 `data/genomes/` 替换为从 NCBI RefSeq 下载的完整细菌基因组，并在有 BLAST+ 的集群环境下运行 MapReduce 部分，再将真实特征矩阵替换 `data/homolog_features.csv` 后重跑聚类脚本。

---

## 七、引用

如使用本项目代码，请引用：
- Li Y, Guan L, Becher I, et al. Jumbo phage killer immune system targets early infection of nucleus-forming phages[J]. Cell, 2025, 188(8): 2127-2140.e21. DOI: 10.1016/j.cell.2025.02.016.
- Altschul S F, et al. Basic local alignment search tool[J]. J Mol Biol, 1990, 215(3): 403-410.
- Dean J, Ghemawat S. MapReduce: simplified data processing on large clusters[J]. CACM, 2008, 51(1): 107-113.
