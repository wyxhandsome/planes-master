# GitHub 部署指南

## 步骤1：在GitHub上创建新仓库

1. 登录你的GitHub账号
2. 点击右上角的「+」号，选择「New repository」
3. 仓库名称可以设置为 `plane-master` 或其他你喜欢的名称
4. 选择「Public」（公开）仓库
5. 点击「Create repository」按钮

## 步骤2：推送本地代码到GitHub

在终端中执行以下命令（将 `username` 替换为你的GitHub用户名，`repository-name` 替换为你创建的仓库名称）：

```bash
git remote add origin https://github.com/username/repository-name.git
git push -u origin master
```

## 步骤3：启用GitHub Pages

1. 进入你的GitHub仓库页面
2. 点击「Settings」选项卡
3. 向下滚动到「GitHub Pages」部分
4. 在「Source」下拉菜单中，选择「master branch」
5. 点击「Save」按钮
6. 稍等几分钟，GitHub会为你生成一个公开的网站链接

## 步骤4：获取网站链接

在「GitHub Pages」部分，你会看到一个类似于 `https://username.github.io/repository-name/` 的链接，这就是你的网站公开访问地址。

## 步骤5：测试网站

打开生成的链接，你应该能够看到你的「打飞机大师」网站，包括视频和投票功能。

## 步骤6：搜索引擎索引（可选）

要让百度等搜索引擎找到你的网站，你可以：

1. 确保你的网站内容有足够的文本信息
2. 提交网站到百度站长平台：https://ziyuan.baidu.com/
3. 等待搜索引擎爬虫索引你的网站

## 注意事项

- 视频文件较大时，GitHub可能会限制上传大小。如果遇到问题，可以考虑使用视频托管服务（如YouTube）并在网站中嵌入视频。
- GitHub Pages网站通常在几分钟内更新，但有时可能需要更长时间。
- 确保你的仓库设置为公开，这样搜索引擎才能索引你的网站。