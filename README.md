# FavorInventory

一个用于游戏蔚蓝档案的小工具，能够根据道具页面的截图，统计持有礼物数量，并计算赠送给特定学生能够提升的好感度。

## Usage
需要 git 以及 Python 3.8+：
```bash
# 克隆仓库
git clone https://github.com/k96e/FavorInventory.git
cd FavorInventory

# 安装依赖
pip install -r requirements.txt

# 启动GUI
python FavorInventory.py
```

## Tips
- 适用于所有服务器，毕竟图标文字都是一样的
- 角色喜好和礼物数据来自[SchaleDB](https://schaledb.com/)，数据文件位于`data`目录下
- 角色列表更新时，手动删除`data/students.json`文件，会自动从SchaleDB重新下载最新数据
- 保证截图完整清晰，**不要进行裁剪，务必保证截图为横向的游戏窗口全屏**
- 截图时请筛选过滤礼物，避免截图中出现其他物品
- 多张截图确保每个礼物都至少一次完整显示，可以重复出现
- 截图时确保物品末尾行数量文本显示完整，或完全不显示（将忽略该行），同时首行的图标尽可能完整，避免误识别

所有引用的礼物图标版权归属 Blue Archive & Nexon Games