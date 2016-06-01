# CSLint

目前，在js开发过程中，我们引入了 ESLint，进行代码检测，从而为统一整个前端 js 代码风格提供了可能。另外，ESLint 社区活跃，规则众多，还对空白、空行、单引号、双引号等提供了自动修复功能。基于此，我们选择了 ESLint。然后，我们创建了自己的统一的 ESLint 配置 [eslint-config-sm](http://github.com/smocean/eslint-config-sm)。也由于 ESLint 规则众多，每个规则都是独立的，而且要协同工作，不被 ESLint 团队认为是极其重要的规则是不会合并到 ESLint 核心库里的。于是，我们创建了自己的 ESLint 插件[eslint-plugin-sm](http://github.com/smocean/eslint-plugin-sm), 提供了禁用 tab 自动修复 和 声明语句后增加空行的自动修复。

如你所见所用，如果把整个代码检测工具搭建起来，你需要安装：
```
$ npm install eslint -g
$ npm install eslint-config-sm -g
$ npm install eslint-plugin-sm -g
$ npm install eslint-plugin-react -g
$ npm install eslint-plugin-babel -g
	.
	.
	.

```
天啊，安装这么多，都是什么鬼？

如何升级？
```
$ npm update eslint -g
$ npm update eslint-config-sm -g
$ npm update eslint-plugin-sm -g
$ npm update eslint-plugin-react -g
$ npm update eslint-plugin-babel -g
	.
	.
	.
```

天啊，又这么多，远离我！！！


是的，这就是 cslint 的初衷：

>“我只需要 **代码检测** 和 **格式化**”

安装：
```
$ npm install cslint -g
```
升级：
```
$ npm update cslint -g
```

###CSLint 还要做什么

**CSLint**，即 **code style lint**，既然是代码风格检测，自然而然，对前端而言，html 和 css 是不可或缺的。

是的，CSLint 还会提供 对 html 和 css (\*.css，\*.sass，\*.scss，\*.less)文件的代码检测及修复。


### 不是已经有[FECS](https://github.com/ecomfe/fecs)了吗

是的，fecs就在那里。目前还没有发现其他类似项目能同时提供对 html / js / css 代码检测及格式化，从这一点而言，fecs独占鳌头。

那么 CSLint 价值何在？

1. 简洁。FECS 的 js 代码检测是基于 ESLint的，格式化用的是 fixmyjs 与 jformatter。cslint 的 js 代码检测和自动修复都是基于 ESLint，只是对 ESLint 进行封装，不做修改。如果你是 ESLint 粉，切换到 cslint 毫无压力。
2. pluggable。在 CSLint 中，你仍然可以使用的 ESLint 插件。自己提交的规则不被认可？打插件！
3. 平台性。我们更希望把 CSLint 打造成代码检测平台。不单单是只针对前端。


### TODOS

* [ ] 封装 ESLint  
	* [ ] 提供检测和自动修复命令行
* [ ] 封装 stylelint
    * [ ] 提供检测和自动修复命令行
* [ ] 提供对 html 代码检测
* [ ] 自动修复正确性验证
* [ ] CSLint 与 FECS 性能对比
* [ ] 提供对 Sublime text 和 vim 的插件支持
