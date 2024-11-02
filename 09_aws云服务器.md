# 1. amazon页面

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240228-202442.png" alt="Image Description" width="1000">
</p>



# 2. 终止EC2实例

### 1. EC2的资源

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240328-171853.png" alt="Image Description" width="900">
</p>


### 2. 账单和成本管理

- 点击右上角中的 `账单和成本管理`，查看`Free Tier`（免费套餐）

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240405-152601.png" alt="Image Description" width="900">
</p>


- EC2收费项目

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240328-172646.png" alt="Image Description" width="900">
</p>

- cloudwatch：每个月有3个仪表盘的免费额度

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240405-154137.png" alt="Image Description" width="900">
</p>

访问CloudWatch：在管理控制台的搜索框中输入`“CloudWatch”`并选择它，以访问CloudWatch服务的主界面。


### 3. Cost Explorer

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240328-173026.png" alt="Image Description" width="900">
</p>


### 4. 停止/终止实例

AWS EC2云服务器中的"停止实例"和"终止实例"是两种不同的操作，它们有以下主要区别：

1. 停止实例：

- 当你停止一个EC2实例时，该实例会进入停止状态，但是实例上的数据不会丢失，存储在实例存储卷（如果有）上的数据除外。
- 停止状态的实例不会产生计算资源的费用，但是你仍然会为实例使用的EBS卷存储支付费用。
- 你可以在任何时候重新启动已停止的实例，恢复其运行状态，且IP地址可能会改变（除非配置了弹性IP地址）。

2. 终止实例：

- 终止一个EC2实例意味着永久删除该实例，实例一旦被终止，与之相关联的任何非持久性存储（如实例存储）都会被删除，EBS卷（除非设置为在终止时不删除）也会被删除。
- 终止后的实例无法恢复，你将无法再次启动该实例。
- 一旦实例被终止，你就不会再为该实例产生任何费用。

总结来说，"停止实例"可以视为暂时性地关闭实例，不产生计算费用，但保留数据以便将来可能重新启动；而"终止实例"是永久性地删除实例和其部分数据，此操作不可逆。在决定使用哪种操作之前，需要根据你对实例的需求和未来计划来仔细考虑。

- 英文页面操作

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20241102-131159.png" alt="Image Description" width="900">
</p>

- 提示确认

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20241102-131237.png" alt="Image Description" width="600">
</p>

- 实例删除后的页面

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20241102-131628.png" alt="Image Description" width="900">
</p>

- 中文页面操作

<p align="center">
<img src="https://19640810.xyz/05_image/01_imageHost/20240328-173701.png" alt="Image Description" width="900">
</p>


