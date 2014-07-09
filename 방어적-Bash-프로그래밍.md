# 방어적 BASH 프로그래밍
* 본 문서는 [Defensive BASH programming](http://www.kfirlavi.com/blog/2012/11/14/defensive-bash-programming/)를 번역한 문서입니다.
* 발번역입니다. 수정사항이 발견되면 알려주세요.
## Immutable global vriables
* 글로벌은 최소화하게 유지하도록 노력한다.
* 대문자 네이밍(UPPER_CASE)
* readonly 선언
* 모호한 $1, $2,.. 들을 글로벌로 대체하여 사용한다.
* 프로그램에서 항상 글로벌을 사용한다
```bash
readonly PROGRAM=$(basenmae $0)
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
  echo $FUNCnAME $@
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
