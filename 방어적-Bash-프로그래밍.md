# 방어적 BASH 프로그래밍
* 본 문서는 [Defensive BASH programming](http://www.kfirlavi.com/blog/2012/11/14/defensive-bash-programming/)를 번역한 문서입니다.
* 발번역입니다. 수정사항이 발견되면 알려주세요.
## Immutable global variables
* 글로벌은 최소화하게 유지하도록 노력한다.
* 대문자 네이밍(UPPER_CASE)
* readonly 선언
* 모호한 $1, $2,.. 들을 글로벌로 대체하여 사용한다.
* 프로그램에서 항상 글로벌을 사용한다
```bash
readonly PROGRAM=$(basename $0)
readonly PROGDIR=$(readlink -m $(dirname $0))
readonly ARGS="$@"
```

## Everything is local
* 모든 변수는 로컬이어야 한다.
* 
```bash
change_owner_of_file() {
    local filename=$1
    local user=$2
    local group=$3
    chown $user:$group $filename
}
```



```bash
change_owner_of_files() {
    local user=$1; shift
    local group=$1; shift
    local files=$@
    local i

    for i in $files
    do
        chown $user:$group $i
    done
}
```
* 전달인자를 이용한 셀프 문서화
* for 반복문에서 보통 사용하는 i변수. 이런것들을 local로 선언하는게 중요
* local변수는 global 범위에서는 작동하지 않는다.
```bash
kfir@goofy ~ $ local a
bash: local: can only be used in a function
```

## main()
* 모든 변수들을 local로 유지하는 것을 돕는다.
* 함수적 프로그래밍을 위한 직관적임.
* global 명령어으로는 코드안에서 main만을 사용한다.
```bash
main() {
	local files="/tmp/a /tmp/b"
    local i
    
    for i in $files
    do
    	change_owner_of_file kfir users $i
    done
}
main
```

## Everything is a function
* 글로벌하게 실행할 수 있는 코드는 다음과 같다.
 * immutable하게 선언한 전역변수
 * main
* 코드를 깨끗하게 유지한다.
* 처리순서는 설명적이게 된다.
```bash
main () {
      local files=$(ls /tmp | grep pid | grep -v daemon)
}
```
* 이전 소스보다 훨씬 좋다. 
```bash
temporary_files() {
	local dir=$1
    
    ls $dir \
    	| grep pid \
        | grep -v daemon 
} 
main () {
	local files=$(temporary_files /tmp)
}
```
* Test example
```bash
test_temporary_files() {
    local dir=/tmp

    touch $dir/a-pid1232.tmp
    touch $dir/a-pid1232-daemon.tmp

    returns "$dir/a-pid1232.tmp" temporary_files $dir

    touch $dir/b-pid1534.tmp

    returns "$dir/a-pid1232.tmp $dir/b-pid1534.tmp" temporary_files $dir
}
```
* 이 테스트는 main()에 관심을 두지 않았다.

## Debugging functions
* -x 옵션을 이용해 실행하기
```bash
bash -x my_prog.sh
```
* 작은 코드 부분에 대한 디버깅은 "set -x" 와 "set +x"을 이용한다. 해당 블럭에 대해서만 디버그를 출력한다.
```bash
temporary_files() {
  local dir=$1

  set -x 
  ls $dir \
    | grep pid \
    | grep -v daemon 
  set +x
}
```
* 함수이름과 전달인자의 출력은 아래와 같다.
```bash
temporary_files() {
  echo $FUNCNAME $@
  local dir=$1
  
  ls $dir \
    | grep pid \
    | grep -v daemon 
}
```
* 함수 호출 
```bash
temporary_files /tmp
```
* 다음과 함께 표출출력을 한다
```bash
temporary_files /tmp
```

## 코드 명확성(Code Clarity)
* 이 코드는 어떤가요?
```bash
main() {
  local dir=/tmp

  [[ -z dir ]] \
    && do_something...

  [[ -n dir ]] \
    && do_something...

  [[ -f dir ]] \
    && do_something...

  [[ -d dir ]] \
    && do_something...
main
```

* 여러분의 코드로 말해보자(Let your code speak)
```bash
is_empty() {
	local var=$1
	[[ -z $var ]]
}

is_not_empty() {
	local var=$1
	[[ -n $var ]]
}

is_file() {
	local file=$1
	[[ -f $file ]]
}

is_dir() {
	local dir=$1
	[[ -d $dir ]]
}

main() {
  local dir=/tmp

  is_empty $dir \
    && do_something...

  is_not_empty $dir \
    && do_something...

  is_file $dir \
    && do_something...

  is_dir $dir \
    && do_something...
main
```

##  각 라인에 한가지만..
* "\"을 이용해서 브레이크 표현을 합니다.
* 예)
```bash
temporary_files() {
  local dir=$1
  ls $dir | grep pid | grep -v daemon
}
```
* 좀더 깨끗하게 작성할수 있습니다.
```bash
temporary_files() {
  local dir=$1
  ls $dir \
    | grep pid \
    | grep -v daemon
}
```
* 들어쓰기한 라인의 시작점에 심볼
* 끝부분에 심볼의 나쁜예
```bash
temporary_files() {
  local dir=$1
  ls $dir \ |
      grep pid \ |
      grep -v daemon
}
```
* 라인과 연결되는 것들을 깨끗하게 볼 수 있는 좋은 예
```bash
print_dir_if_not_empty() {
    local dir=$1

    is_empty $dir \
        && echo "dir is empty" \
        || echo "dir=$dir"
}
```

## usage 출력하기
* 이렇게는 하지 말자
```bash
echo "this prog does:..."
echo "flags:"
echo "-h print help"
```
* 함수를 이용하자
```bash
usage() {
  echo "this prog does:..."
  echo "flags:"
  echo "-h print help"
}
```
* echo 가 매 라인별로 반복된다. 여기 문서를 참고하면
```bash
usage() {
  cat <<- EOF
      usage: $PROGNAME options
    
    Program deletes files from filesystems to release space. 
    It gets config file that define fileystem paths to work on, and whitelist rules to 
    keep certain files.

    OPTIONS:
       -c --config              configuration file containing the rules. use --help-config to see the syntax.
       -n --pretend             do not really delete, just how what you are going to do.
       -t --test                run unit test to check the program
       -v --verbose             Verbose. You can specify more then one -v to have more verbose
       -x --debug               debug
       -h --help                show this help
          --help-config         configuration help

    
    Examples:
       Run all tests:
       $PROGNAME --test all

       Run specific test:
       $PROGNAME --test test_string.sh

       Run:
       $PROGNAME --config /path/to/config/$PROGNAME.conf

       Just show what you are going to do:
       $PROGNAME -vn -c /path/to/config/$PROGNAME.conf
    EOF
}
```
* 각 라인의 시작에는 실제 tab '\t'을 사용해야한다.
* 여러분이 사용하는 tab이 4 space라면 아래명령어를 이용해서 tab으로 변경할수 있다.
```bash
:s/^    /\t/
```

## Command Line Arguments
* 위에 usage함수를 보통하는 예제가 여기 있다.
* 이코드는 [Kirk’s blog post - bash shell script to use getopts with gnu style long
positional parameters](http://kirk.webfinish.com/2009/10/bash-shell-script-to-use-getopts-with-gnu-style-long-positional-parameters/) 에서 이 코드를 얻었다.
```bash
cmdline() {
    # got this idea from here:
    # http://kirk.webfinish.com/2009/10/bash-shell-script-to-use-getopts-with-gnu-style-long-positional-parameters/
    local arg=
    for arg
    do
        local delim=""
        case "$arg" in
            #translate --gnu-long-options to -g (short options)
            --config)         args="${args}-c ";;
            --pretend)        args="${args}-n ";;
            --test)           args="${args}-t ";;
            --help-config)    usage_config && exit 0;;
            --help)           args="${args}-h ";;
            --verbose)        args="${args}-v ";;
            --debug)          args="${args}-x ";;
            #pass through anything else
            *) [[ "${arg:0:1}" == "-" ]] || delim="\""
                args="${args}${delim}${arg}${delim} ";;
        esac
    done

    #Reset the positional parameters to the short options
    eval set -- $args

    while getopts "nvhxt:c:" OPTION
    do
         case $OPTION in
         v)
             readonly VERBOSE=1
             ;;
         h)
             usage
             exit 0
             ;;
         x)
             readonly DEBUG='-x'
             set -x
             ;;
         t)
             RUN_TESTS=$OPTARG
             verbose VINFO "Running tests"
             ;;
         c)
             readonly CONFIG_FILE=$OPTARG
             ;;
         n)
             readonly PRETEND=1
             ;;
        esac
    done

    if [[ $recursive_testing || -z $RUN_TESTS ]]; then
        [[ ! -f $CONFIG_FILE ]] \
            && eexit "You must provide --config file"
    fi
    return 0
}
```
* 이것을 사용하고 싶다면 불변(immutable) ARGS 변수를 이용한다.
```bash
main() {
  cmdline $ARGS
}
main

## Unit Testing
* 고수준프로그래밍언어에서 매우 중요하다.
* 유닛테스트를 위해서 [shunit2](http://code.google.com/p/shunit2/)을 이용한다.
```bash
test_config_line_paths() {
    local s='partition cpm-all, 80-90,'

    returns "/a" "config_line_paths '$s /a, '"
    returns "/a /b/c" "config_line_paths '$s /a:/b/c, '"
    returns "/a /b /c" "config_line_paths '$s   /a  :    /b : /c, '"
}

config_line_paths() {
    local partition_line="$@"

    echo $partition_line \
        | csv_column 3 \
        | delete_spaces \
        | column 1 \
        | colons_to_spaces
}

source /usr/bin/shunit2
```
* 여기 df명령어를 이용한 다른 예제가 있다.
```bash
DF=df

mock_df_with_eols() {
    cat <<- EOF
    Filesystem           1K-blocks      Used Available Use% Mounted on
    /very/long/device/path
                         124628916  23063572 100299192  19% /
    EOF
}

test_disk_size() {
    returns 1000 "disk_size /dev/sda1"

    DF=mock_df_with_eols
    returns 124628916 "disk_size /very/long/device/path"
}

df_column() {
    local disk_device=$1
    local column=$2

    $DF $disk_device \
        | grep -v 'Use%' \
        | tr '\n' ' ' \
        | awk "{print \$$column}"
}

disk_size() {
    local disk_device=$1

    df_column $disk_device 2
}
```
* 이 테스트에서 DF 를 readonly로 선언하지 않은 것은 "shunit2"가 전역 변수에서 변경되는 것을 허락하지 때문이다.(???)
* 