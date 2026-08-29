在运行工具之前设置搜索路径。

```bash
echo $HOME
echo $PATH
export TARGET="$HOME/$PATH"
test $x = $y && echo ok
```

在正文中，相同的变量以 $HOME 和 $PATH 的形式出现，而拼接形式
`"$HOME/$PATH"` 则保留在反引号范围内。类似 $x=$y 这样的 shell 比较在一行中出现时，不应被误认为等式。