---
layout: post
title: "Shell 脚本入门：从第一行 shebang 到写出可靠的自动化脚本"
categories: essay
---

Shell 脚本是把一串终端命令写进文件、让计算机按顺序自动执行的程序。它不神秘：你平时在终端里敲的 `ls`、`cp`、`grep`，写进一个文本文件，再加上变量、判断和循环，就成了一个脚本。学它的理由也很实际：备份文件、检查日志、批量改名、部署前做一轮环境检查，这类重复劳动用脚本做，又快又不容易漏。

这篇文章面向刚接触 Linux 或 macOS 命令行的读者，从零讲清 Shell 脚本的核心语法和可靠写法：变量与引用、参数与退出码、条件判断、循环、函数、错误处理、文本处理，以及三个可直接改用的实战脚本。文中的例子以 Bash 为准，并在关键处标明哪些写法只属于 Bash、哪些是更通用的 POSIX 写法。

## 一、先把几个词说清楚

**终端（terminal）** 是你输入命令、看输出的窗口。**Shell** 是在终端背后解释命令的程序：它读你输入的一行文字，拆成命令名和参数，找到对应的程序并运行它，再把结果显示回来。终端只是窗口，Shell 才是干活的解释者。

常见的 Shell 有好几种。**Bash（Bourne Again Shell）** 是 Linux 上最常见的 Shell，也是本文的主角。**sh** 是更古老、更基础的 Shell 规格，今天在许多系统上 `/bin/sh` 实际上是 Bash 或 Dash（一个追求小而快的 Shell 实现）在以兼容模式运行。**zsh** 是 macOS 现在的默认交互 Shell，语法与 Bash 大体相近但细节不同。**POSIX** 是电气和电子工程师协会（IEEE）维护的一套操作系统接口标准，它规定了 sh 应具备的最小语法；只写 POSIX 语法的脚本能在几乎所有 Unix 类系统上运行，而 Bash 在此之外还提供了数组、`[[ ]]` 等扩展功能。

写脚本时第一个决定就是：这个脚本打算用哪个 Shell 运行？本文的答案是 Bash，因为它的功能完整、资料最多、Linux 服务器上几乎必备。如果你的脚本只需要最基础的语法、还要跑在嵌入式设备或极简容器里，就把目标收窄到 POSIX sh，并避免使用 Bash 专属语法。

还有三个贯穿全文的概念。**标准输入（stdin）** 是程序读数据的地方，通常是键盘；**标准输出（stdout）** 是程序正常输出的地方，通常是终端屏幕；**标准错误（stderr）** 是程序报告错误的地方，默认也显示在屏幕上，但和标准输出是两条独立的通道。后面讲重定向时，这三条通道会被分别搬来搬去。

**退出码（exit status）** 是每个命令结束时返回的一个整数：`0` 表示成功，非 `0` 表示失败，具体数值由程序自己定义。Shell 脚本的判断逻辑几乎全部建立在退出码上：`if` 问的不是"真假"，而是"这条命令成功了吗"。

## 二、第一个脚本：shebang 与执行权限

新建文件 `hello.sh`，写入：

```bash
#!/usr/bin/env bash
# 这是注释：以 # 开头，Shell 会忽略它（第一行除外，见下文）
name=${1:-world}
printf 'hello %s\n' "$name"
```

逐行解释。第一行 `#!/usr/bin/env bash` 叫 **shebang**：当一个文本文件被当作程序执行时，操作系统内核会看文件开头的 `#!`，用它后面指定的解释器来运行这个文件。这里写 `/usr/bin/env bash` 而不是写死 `/bin/bash`，是因为 `env` 会按系统的命令搜索路径去找 `bash`，在不同发行版上更稳妥。注意 shebang 只在"直接执行文件"时起作用；如果你用 `bash hello.sh` 运行，Shell 会忽略第一行，直接用当前这个 Bash 解释。

第二行是注释。第三行 `name=${1:-world}` 把第一个命令行参数赋给变量 `name`；`${1:-world}` 的意思是：如果 `$1` 未设置或为空，就用 `world` 代替。第四行用 `printf` 输出。`printf` 比 `echo` 更适合脚本：它的格式控制明确，不同系统之间行为一致；`%s` 是字符串占位符，`\n` 是换行。

让脚本可执行，然后运行它：

```bash
chmod +x hello.sh
./hello.sh
./hello.sh Alice
```

`chmod +x` 给文件加上执行权限。运行脚本要写 `./hello.sh` 而不是 `hello.sh`，是因为 Shell 只在 **PATH**（一个存放目录列表的环境变量，Shell 按它逐个目录寻找命令）里找命令，当前目录通常不在 PATH 中——这是出于安全考虑，防止有人把恶意程序伪装成常用命令名放在当前目录里。用 `./` 明确告诉 Shell：我要运行的就是当前目录下的这个文件。

还有一种运行方式是 `source hello.sh`（或 `. hello.sh`）：它不启动新进程，而是在当前 Shell 里逐行执行脚本，脚本里改的变量会留在当前环境中。普通脚本用 `./` 或 `bash` 运行即可；只有当你想让脚本修改当前终端的环境（比如设置变量、切换目录）时才用 `source`。原因是进程有父子之分：当前 Shell 启动的脚本进程是子进程，子进程改自己的环境不会影响父进程，`source` 绕开了子进程这一层。

## 三、变量、引用与展开

变量赋值的基本规则只有一条，但新手几乎都会栽在上面：**等号两边不能有空格**。

```bash
count=3        # 正确
count = 3      # 错误：Shell 会把 count 当命令、= 和 3 当参数
```

原因是 Shell 按空格拆词：`count = 3` 是三个词，于是它试图运行名为 `count` 的命令。赋值必须是"一个词"。

使用变量时写 `$count` 或 `${count}`。花括号在变量名后紧跟其他字符时是必需的：`${count}0` 表示变量值后面接一个 `0`，而 `$count0` 会被理解成名为 `count0` 的变量。

**引用（quoting）** 是 Shell 脚本里最重要、也最容易被低估的一课。Shell 在运行命令前会做一系列**展开（expansion）**：把变量换成值、把通配符换成文件名列表、把结果按空格拆成多个词（这一步叫**词拆分，word splitting**）。引用就是用来控制展开的：

```bash
name="a b"
printf '%s\n' "$name"   # 输出一行：a b（双引号内变量展开，但结果不拆词）
printf '%s\n' $name     # 输出两行：a、b（无引号，结果被拆成两个词）
printf '%s\n' '$name'   # 输出字面量：$name（单引号内什么都不展开）
```

规则可以浓缩成一句话：**变量引用几乎永远要加双引号**，即写 `"$name"` 而不是 `$name`。只有当你明确想让结果被拆成多个词、或想让通配符展开时，才故意不加引号。文件名里有空格、变量为空、路径带特殊字符——这些事故的根源几乎都是漏了双引号。

几个常用的展开形式：

```bash
path=/var/log/app.log
printf '%s\n' "${path##*/}"    # app.log：去掉最长的前缀 */（取文件名）
printf '%s\n' "${path%/*}"     # /var/log：去掉最短的后缀 /*（取目录）
printf '%s\n' "${path%.log}"   # /var/log/app：去掉后缀 .log
printf '%s\n' "${#path}"       # 字符串长度
today=$(date +%F)              # 命令替换：把命令的输出赋给变量
total=$((3 + 4 * 5))           # 算术展开：整数运算，结果 23
```

`$(...)` 是**命令替换（command substitution）**：先运行括号里的命令，把它的标准输出捕获下来当作字符串。旧写法是反引号 `` `...` ``，新脚本一律用 `$(...)`，因为它可以嵌套、也更容易读。

Bash 还支持**数组（array）**，即一个变量装多个值：

```bash
files=("a b.txt" "c.txt")
for f in "${files[@]}"; do
  printf 'file=[%s]\n' "$f"
done
```

`"${files[@]}"` 把每个元素展开为独立的词，带空格的文件名不会被拆坏。数组是 Bash 扩展，POSIX sh 没有。

环境变量与普通变量的区别在于：环境变量会被子进程继承。用 `export` 把普通变量提升为环境变量：

```bash
export EDITOR=vim
```

脚本里临时给某个命令设环境变量，可以写在命令前面，只对这一次运行有效：`TZ=UTC date`。

## 四、输入输出、重定向与管道

每个进程默认有三个通道：0 号是标准输入，1 号是标准输出，2 号是标准错误。**重定向（redirection）** 就是把这些通道改接到文件上：

```bash
printf 'hello\n' > out.txt        # 标准输出写入文件（覆盖）
printf 'again\n' >> out.txt       # 追加，不覆盖
command 2> err.txt                # 标准错误写入文件
command > all.txt 2>&1            # 输出与错误都进同一个文件
command > /dev/null 2>&1          # 全部丢弃（/dev/null 是"黑洞"设备）
sort < names.txt                  # 把文件内容喂给标准输入
```

`2>&1` 的意思是"把 2 号通道复制到 1 号通道当前指向的地方"，所以顺序很重要：`> all.txt 2>&1` 是先把输出指向文件、再把错误指向输出（即文件）；写反成 `2>&1 > all.txt`，错误会先指向终端、然后输出才改指文件，错误就留在屏幕上了。

**管道（pipe）** 用 `|` 把一个命令的标准输出接到下一个命令的标准输入，这是 Unix 工具组合的核心机制：

```bash
grep 'ERROR' app.log | sort | uniq -c | sort -rn | head
```

这一行从日志里挑出含 `ERROR` 的行，排序，去重计数，再按次数倒序取前十行。每个工具只做一件事，管道把它们串成流水线。`tee` 命令可以在管道中间把数据复制一份到文件、同时继续往后传，适合"既看输出又存档"。

一个容易忽略的事实：管道里每个命令通常运行在**子 Shell** 中——子 Shell 是当前 Shell 复制出的子进程，它改的变量不会带回主脚本。`count=0; printf 'a\nb\n' | while read -r line; do count=$((count+1)); done; echo "$count"` 输出的是 `0`，因为循环在子进程里计数。解决办法是把循环的输入改成重定向（如下），或用**进程替换** `<(...)`：它把一条命令的输出伪装成一个文件路径，写法是 `while ...; done < <(command)`，循环仍在当前 Shell 中运行。

```bash
count=0
while IFS= read -r line; do
  count=$((count + 1))
done < input.txt
printf '%s\n' "$count"
```

`IFS`（Internal Field Separator，内部字段分隔符，决定 Shell 按哪些字符拆词）设为空，`read` 就不会吃掉行首行尾的空白，`-r` 让反斜杠按字面处理——这两个细节在逐行读文件时几乎总是应该带上。

## 五、参数与退出码

脚本接收参数的方式和函数一样，靠位置参数：

```bash
#!/usr/bin/env bash
printf 'script=%s\n' "$0"     # 脚本名
printf 'first=%s\n' "$1"      # 第一个参数
printf 'count=%s\n' "$#"      # 参数个数
printf 'all: %s\n' "$@"       # 全部参数（"$@" 展开为逐个独立的词）
```

`"$@"` 和 `"$*"` 的区别：`"$@"` 把每个参数展开为独立的词（参数里有空格也不拆坏），`"$*"` 把所有参数拼成一个字符串。转发参数给另一个命令时，用 `"$@"`。

`$?` 是上一条命令的退出码。脚本用 `exit N` 以指定退出码结束；不写 `exit` 时，脚本的退出码等于最后一条命令的退出码。约定是：`0` 成功，`1` 一般失败，`2` 用法错误（如参数不对），其他数值自定但要在脚本里注释说明。

参数个数不对时，脚本应该打印用法并退出，而不是带着空变量继续跑：

```bash
if [[ $# -ne 1 ]]; then
  printf 'usage: %s <file>\n' "$0" >&2
  exit 2
fi
```

错误信息写到标准错误（`>&2`），这样调用方把标准输出重定向到文件时，错误提示仍会出现在终端上。

参数多时可以用 `getopts` 解析短选项（如 `-v`、`-o file`），它是 Shell 内建的参数解析工具：

```bash
verbose=0
while getopts 'vo:' opt; do
  case $opt in
    v) verbose=1 ;;
    o) output=$OPTARG ;;
    *) printf 'usage: %s [-v] [-o file]\n' "$0" >&2; exit 2 ;;
  esac
done
shift $((OPTIND - 1))
```

选项字符串 `'vo:'` 表示 `-v` 是开关、`-o` 需要带一个值；`$OPTARG` 是该值；循环结束后 `shift` `OPTIND`（getopts 维护的『下一个待处理参数的序号』）指向第一个非选项参数，`shift $((OPTIND - 1))` 把已解析的选项移走，剩下的就是位置参数，剩下的就是位置参数。长选项（`--verbose`）`getopts` 不支持，需要时手动写 `case` 解析或改用其他语言。

## 六、条件判断

`if` 判断的是命令的退出码：

```bash
if grep -q 'ERROR' app.log; then
  printf 'found errors\n'
else
  printf 'clean\n'
fi
```

`grep -q` 不输出匹配行，只用退出码回答"找到没有"：找到返回 0，没找到返回 1。

做文件与字符串测试时，Bash 里推荐用 `[[ ]]`，它是 Bash 的条件表达式语法，比老的 `[ ]`（本质是一个叫 `test` 的命令）更安全：变量不用担心词拆分，还支持模式匹配。

```bash
if [[ -f $file ]]; then ...        # 存在且是普通文件
if [[ -d $dir ]]; then ...         # 存在且是目录
if [[ -s $file ]]; then ...        # 存在且非空
if [[ -z $var ]]; then ...         # 字符串为空
if [[ -n $var ]]; then ...         # 字符串非空
if [[ $name == *.log ]]; then ...  # 模式匹配（右侧不加引号才作模式）
if [[ $a -eq $b ]]; then ...       # 整数相等；-ne 不等、-lt 小于、-gt 大于
if [[ $a == "$b" ]]; then ...      # 字符串相等
```

注意 `[[ ]]` 里变量仍建议加引号，习惯一致、少出错；但模式匹配时右侧故意不加引号，`*` 才会被当作通配符而不是字面星号。

多分支用 `case`，比一串 `elif` 更清楚：

```bash
case $1 in
  start) printf 'starting\n' ;;
  stop)  printf 'stopping\n' ;;
  *)     printf 'unknown command: %s\n' "$1" >&2; exit 2 ;;
esac
```

`&&` 与 `||` 是短路组合：`A && B` 表示 A 成功才运行 B；`A || B` 表示 A 失败才运行 B。它们常用来写"成功了就继续、失败了就处理"：

```bash
mkdir -p "$dir" && cd "$dir" || { printf 'cannot enter %s\n' "$dir" >&2; exit 1; }
```

## 七、循环

`for` 遍历一个列表：

```bash
for f in *.log; do
  [[ -e $f ]] || continue
  printf '%s\n' "$f"
done
```

这里有个坑：如果当前目录没有 `.log` 文件，`*.log` 不会展开成空列表，而是保持字面字符串 `*.log`，循环会拿着这个假文件名跑一次。上面的 `[[ -e $f ]] || continue` 就是防这个的；Bash 里也可以先 `shopt -s nullglob`（`shopt` 是 Bash 的选项开关命令，`-s` 表示启用某选项），让无匹配的通配符展开为空。

遍历文件时不要用 `for f in $(ls)`：`ls` 的输出会被词拆分，带空格的文件名立刻碎掉。用通配符 `*.log` 或 `find`：

```bash
find . -type f -name '*.log' -print0 |
while IFS= read -r -d '' f; do
  printf '%s\n' "$f"
done
```

`-print0` 用空字符（NUL）分隔文件名，`read -d ''` 按空字符读入，这样文件名里有空格甚至换行都不会出错。空字符是唯一不能出现在文件名里的字符，所以它是分隔文件名的最可靠选择。

`while` 循环适合"条件成立就一直做"和逐行处理：

```bash
while IFS= read -r line; do
  printf 'got: %s\n' "$line"
done < input.txt
```

`break` 跳出循环，`continue` 跳过本轮。计数循环可以用 Bash 的算术形式：`for ((i = 1; i <= 5; i++)); do ...; done`。

## 八、函数

函数把一段逻辑打包复用。函数接收参数的方式与脚本相同（`$1`、`$2`、`$@`），用 `local` 声明的变量只在函数内有效：

```bash
log() {
  local level=$1
  shift
  printf '[%s] %s\n' "$level" "$*" >&2
}

log INFO 'backup started'
log ERROR 'disk full'
```

函数的"返回值"只有退出码（`return N`，范围 0–255），不能像其他语言那样返回字符串。需要把计算结果带出来时，惯例是让函数把结果打印到标准输出，调用方用命令替换接收：

```bash
file_size() {
  local bytes
  bytes=$(stat -c %s "$1") || return 1
  printf '%s\n' "$bytes"
}

size=$(file_size app.log) || { printf 'stat failed\n' >&2; exit 1; }
```

`stat -c %s` 是 Linux（GNU stat）的写法，`%s` 表示文件大小（字节）；macOS 的 BSD stat 不认 `-c`，对应写法是 `stat -f %z`。跨平台脚本里这处要按系统二选一，或改用 `wc -c < 文件` 取大小（输出带空格，需再修剪）。

函数必须先定义后调用。把函数集中放在脚本前部、主逻辑放在后部，是常见的脚本结构。

## 九、错误处理：让脚本失败时停下来

脚本最危险的失败方式不是报错停下，而是某一步失败了还继续往下跑，把错误放大。Bash 脚本的常用开头是：

```bash
#!/usr/bin/env bash
set -euo pipefail
```

三个开关分别是：`-e` 让脚本在命令失败时立即退出（少数语境例外，如 `if` 条件里）；`-u` 让引用未定义变量时报错退出（能抓住变量名拼写错误）；`pipefail` 让管道的退出码取最后一个失败命令的退出码，而不是只看最后一个命令——没有它，`grep ERROR log | wc -l` 里 grep 失败也会被 wc 的成功掩盖。

这组开关不是银弹，有三个必须知道的例外：

1. **"没找到"类命令**：`grep` 没匹配时返回 1，在 `-e` 下会让脚本退出。如果"没找到"是正常情况，要写 `grep ... || true` 或放进 `if` 条件里。
2. **后置自增**：`((count++))` 在 count 为 0 时表达式的值是 0，算术命令以"值为 0 即失败"的规则返回 1，会触发 `-e` 退出。用 `((++count))` 或 `count=$((count + 1))`。
3. **`-e` 的语境例外**：命令出现在 `if`、`while` 条件、`&&`/`||` 左侧等位置时，失败不会触发退出——这正是 `if grep -q ...` 能正常工作的原因。

清理工作用 `trap` 注册：它指定脚本收到**信号**（操作系统发给进程的异步通知，例如你按 Ctrl+C 时进程收到的 SIGINT）或退出时要执行的命令，最常见的用途是删临时文件。

```bash
tmp=$(mktemp)
trap 'rm -f "$tmp"' EXIT
```

`mktemp` 安全地创建一个独占的临时文件（避免多进程撞名，也避免符号链接攻击——符号链接是指向另一个文件路径的特殊文件，攻击者预先在可预测的临时文件名处放一个指向重要文件的符号链接，程序写入时就会误伤目标文件），`trap ... EXIT` 保证脚本无论正常结束还是中途失败都会清理。临时目录用 `mktemp -d`。

涉及删除与覆盖的脚本，守三条规矩：变量可能为空时先检查（`[[ -n $dir ]] || exit 1`），因为 `rm -rf "$dir/"` 在 dir 为空时会变成删根目录；`cd` 后立刻确认成功（`cd "$dir" || exit 1`），否则后续相对路径操作会落到错误目录；先用 `printf` 把要执行的破坏性命令打印出来、或提供 `--dry-run` 开关，确认无误再真执行。

## 十、文本处理三件套

Shell 脚本处理文本主要靠三个工具。**grep** 按模式筛选行：`grep -n 'ERROR' app.log` 显示行号，`grep -c` 只数行数，`grep -v` 反选，`grep -E` 用扩展正则表达式。**sed** 是流编辑器，逐行做替换：`sed 's/old/new/g' file` 把每行的 old 换成 new；`sed -i` 直接改文件，但它的语法在 GNU sed（Linux）与 BSD sed（macOS）之间不兼容（macOS 要求 `sed -i ''`），跨平台脚本要避开或做兼容处理。**awk** 按字段处理结构化文本：`awk '{print $1}'` 打印每行第一个字段，`awk -F: '{print $1}' /etc/passwd` 以冒号为分隔符取用户名列。

**正则表达式（regular expression）** 是描述文本模式的微型语言：`.` 匹配任意单字符，`*` 表示前一个元素重复零或多次，`^` 与 `$` 分别锚定行首行尾，`[0-9]` 匹配一位数字。grep 默认用基本正则，`-E` 切换为扩展正则（`+`、`?`、`|` 等符号不必转义）。

一个原则：处理 JSON（一种用键值对和数组组织数据的文本格式）不要用 grep/sed 硬抠，字段顺序和空白一变就碎；用专门的 JSON 工具 `jq`，或把这部分交给 Python 等语言。Shell 擅长的是"把工具串起来"，不是解析复杂数据结构。

## 十一、实战一：目录备份脚本

把前面讲的零件拼起来。第一个脚本把一个目录打包成带时间戳的压缩包，并保留最近 N 份：

```bash
#!/usr/bin/env bash
set -euo pipefail

src=${1:?usage: backup.sh <source-dir> [dest-dir] [keep]}
dst=${2:-./backups}
keep=${3:-7}

[[ -d $src ]] || { printf 'source not found: %s\n' "$src" >&2; exit 1; }
mkdir -p "$dst"

stamp=$(date +%Y%m%d-%H%M%S)
archive="$dst/backup-$stamp.tar.gz"
tar -czf "$archive" -C "$src" .
printf 'created %s\n' "$archive"

# 只保留最近 keep 份，删掉更旧的
mapfile -t old < <(ls -1t "$dst"/backup-*.tar.gz 2>/dev/null | tail -n +$((keep + 1)))
if (( ${#old[@]} > 0 )); then
  for f in "${old[@]}"; do
    rm -f -- "$f"
    printf 'removed old %s\n' "$f"
  done
fi
```

几个细节：`${1:?...}` 在参数缺失时直接报错并退出，错误信息就是冒号后的文字；`tar -czf` 中 `c` 是创建、`z` 是 gzip（一种常见的单文件压缩格式）压缩、`f` 指定文件名，`-C "$src" .` 表示切到源目录再打包，这样压缩包里不带绝对路径；`mapfile` 把命令输出逐行读进数组（它是 Bash 4.0 才加入的内建命令；macOS 自带的 Bash 是 3.2 版，没有 `mapfile`，在 Mac 上跑这个脚本要先装新版 Bash，或把这一行换成逐行读入的循环 `old=(); while IFS= read -r f; do old+=("$f"); done < <(...)`）；`ls -1t` 按修改时间倒序排列，`tail -n +N` 取第 N 行起的旧文件。清理旧备份前先把名单打印出来再删，是值得养成的习惯——这里的 `printf` 就是干这个的。`(( ${#old[@]} > 0 ))` 这层守卫防的是旧版 Bash 的一个坑：4.4 之前的 Bash 在 `set -u` 下展开空数组会报错退出，备份份数还没超限、没有旧文件可删时就会中招；先数元素个数再循环，空数组时直接跳过。

## 十二、实战二：日志错误检查脚本

第二个脚本统计日志里的错误行数，超阈值时以非零退出码报告，适合放进定时任务（如 cron，Linux 上按时间表自动运行命令的调度器）或监控里：

```bash
#!/usr/bin/env bash
set -euo pipefail

log=${1:?usage: logcheck.sh <logfile> [threshold]}
threshold=${2:-0}

[[ -f $log ]] || { printf 'log not found: %s\n' "$log" >&2; exit 2; }

errors=$(grep -c 'ERROR' "$log" || true)
printf '%s: %s error lines (threshold %s)\n' "$log" "$errors" "$threshold"

if ((errors > threshold)); then
  printf 'ALERT: errors exceed threshold\n' >&2
  grep 'ERROR' "$log" | tail -n 5 >&2
  exit 1
fi
```

`grep -c ... || true` 是关键：grep 没找到匹配时返回 1，但这里"0 条错误"是正常结果，不能让 `-e` 把脚本杀掉。脚本用退出码表达结论（0 正常、1 超阈值、2 用法错误），调用方据此决定要不要报警——这正是退出码作为"程序间通信方式"的典型用法。

## 十三、实战三：批量改名的 dry-run 写法

批量改名最怕改错。稳妥的写法是先只打印将要执行的命令，确认后再真改：

```bash
#!/usr/bin/env bash
set -euo pipefail

dry_run=${DRY_RUN:-1}

for f in *.txt; do
  [[ -e $f ]] || continue
  target="done-$f"
  if [[ $dry_run == 1 ]]; then
    printf 'mv -- %q %q\n' "$f" "$target"
  else
    mv -- "$f" "$target"
  fi
done
```

`%q` 格式把字符串打印成可安全复制回终端的形式（空格会被转义），你能逐字核对将要执行的命令。确认无误后运行 `DRY_RUN=0 ./rename.sh` 真正执行。`mv --` 里的 `--` 表示"后面不再是选项"，防止以 `-` 开头的文件名被误认成参数。这个"先演练、后执行"的模式适用于一切批量破坏性操作。

## 十四、调试与检查

脚本写完先做三件便宜的事。`bash -n script.sh` 只检查语法不执行，能抓住括号不配对、引号没闭合这类低级错误。`bash -x script.sh` 在执行时把每条命令连同展开结果打印出来，是定位"变量值不对"的最快手段；也可以在脚本里用 `set -x` 与 `set +x` 只跟踪可疑段落。

**ShellCheck** 是一个静态分析工具（不运行代码、只读代码找问题），它能自动指出未加引号的变量、危险的 `rm -rf`、无用的 `cat` 等几十类常见错误，并给出修改建议。把 ShellCheck 加入写脚本的流程，相当于给每份脚本配了一个不知疲倦的审查者；它有在线版，也可本地安装，编辑器插件能在你打字时实时标红。

打印变量值排查时，用 `printf '%q\n' "$var"` 而不是 `echo "$var"`：`%q` 会把空格、换行等不可见字符转义显示，"变量里其实有个尾随空格"这类问题一眼可见。

## 十五、常见坑清单

把前面散落的坑汇总成一张检查表，写完脚本逐项过一遍：

- 变量引用漏了双引号：`$var` 应写 `"$var"`，尤其是路径和文件名。
- 赋值等号两边有空格：`a = 1` 不是赋值。
- 用 `for f in $(ls)` 遍历文件：改用通配符或 `find -print0`。
- 通配符无匹配时变成字面字符串：用 `nullglob` 或 `[[ -e $f ]] || continue` 防护。
- `cd` 不检查结果：`cd "$dir" || exit 1`。
- 删除命令的变量可能为空：先 `[[ -n $var ]]` 再 `rm -rf`。
- `grep` 没匹配返回 1 触发 `set -e` 退出：该容忍时加 `|| true`。
- `((count++))` 在值为 0 时返回失败：改用 `((++count))`。
- 管道里的循环改变量不生效：循环在子 Shell 中，改用重定向喂输入。
- 重定向顺序写反：`2>&1` 要写在目标重定向之后。
- 把脚本当 sh 运行却用了 Bash 语法：shebang 写对，或把语法降回 POSIX。
- 在 Windows 上编辑脚本导致行尾变成 CRLF（回车加换行两个字符，Unix 只用换行 LF）：Bash 会把多出的 `\r` 当成命令的一部分报错；用编辑器的 LF 行尾设置，或用 `dos2unix`（把 CRLF 转成 LF 的小工具）转换。

## 十六、什么时候不该用 Shell

Shell 的长处是编排现成工具、处理文件与文本流。出现以下情况时，换语言更划算：需要复杂的数据结构（嵌套字典、多层状态）；要解析 JSON、XML（用标签嵌套组织数据的文本格式）等结构化格式；逻辑分支多到脚本超过几百行、开始需要单元测试；要写长期运行的服务（Shell 没有像样的并发与信号处理）；目标环境是原生 Windows（那是 PowerShell 的地盘，PowerShell 是微软为 Windows 管理设计的 Shell 与脚本语言，语法与 Bash 完全不同）。

经验法则是：脚本在"调用工具 + 简单判断"的层面，Shell 无可替代；一旦开始在脚本里实现算法、维护复杂状态，就该把核心逻辑移到 Python 等通用语言，Shell 只保留启动与编排的薄薄一层。

## 十七、练习

1. 写一个脚本，接收一个目录参数，统计其中 `.log` 文件的个数与总大小，目录不存在时以退出码 2 报错。
2. 把实战二的日志检查改成同时统计 `ERROR` 与 `WARN`，并打印出现次数最多的三条错误消息。
3. 写一个脚本，把当前目录下所有 `.jpeg` 文件改名为 `.jpg`，要求先 dry-run 打印、确认后再执行，且文件名带空格时不出错。
4. 用 `trap` 给备份脚本加上"中途失败时删掉半成品压缩包"的清理逻辑。

## 参考资料

- GNU Bash 官方手册：Bash 语法的权威说明，查任何展开与内建命令的准确语义都以它为准。
- POSIX 标准中 Shell 一章：sh 的最小语法规范，写可移植脚本时对照。
- ShellCheck：静态检查工具及其错误码说明页，每条警告都有成因与改法。
- BashFAQ 与 Greg's Wiki：社区维护的常见问题集，收录了大量真实坑与标准解法。

Shell 脚本的全部秘密可以浓缩成三句话：引用加好双引号，失败要让脚本停下来，破坏性操作先演练再执行。把这三点变成习惯，你的脚本就从"能跑"变成"可靠"。剩下的，就是在真实任务里反复用它——每自动化一件重复劳动，你对命令行的理解就深一层。
