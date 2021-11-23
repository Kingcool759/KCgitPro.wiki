Welcome to the KCgitPro wiki!

## master主干：
    git主分支的名字，默认叫做Master。它是自动建立的，版本库初始化以后，默认就是在主分支在进行开发。
## develop分支：
    日常开发分支，当develop分支中的源代码达到稳定点并准备发布时，所有更改都应该以某种方式合并回master。
## feature分支：
    功能分支，是为了开发某种特定功能，从develop分支上面分出来的。开发完成后，要再并入develop。
## release分支：
    release分支是指发布正式版本之前（即合并到mastre分支之前）
，我们可能需要有一个预发布的版本进行测试而从develop创建的分支。预发布结束以后，必须合并进develop和maseter分支。