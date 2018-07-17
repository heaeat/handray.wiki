**문제**
~~~Assembly
(gdb) disass foo 
Dump of assembler code for function foo:
   0x0000000000400596 <+0>:	push   rbp
   0x0000000000400597 <+1>:	mov    rbp,rsp
   0x000000000040059a <+4>:	mov    DWORD PTR [rbp-0x14],edi
   0x000000000040059d <+7>:	mov    DWORD PTR [rbp-0x18],esi
   0x00000000004005a0 <+10>:	mov    DWORD PTR [rbp-0x1c],edx
   0x00000000004005a3 <+13>:	mov    DWORD PTR [rbp-0x4],0x0
   0x00000000004005aa <+20>:	mov    edx,DWORD PTR [rbp-0x14]
   0x00000000004005ad <+23>:	mov    eax,DWORD PTR [rbp-0x18]
   0x00000000004005b0 <+26>:	add    eax,edx
   0x00000000004005b2 <+28>:	mov    DWORD PTR [rbp-0x4],eax
   0x00000000004005b5 <+31>:	mov    edx,DWORD PTR [rbp-0x4]
   0x00000000004005b8 <+34>:	mov    eax,DWORD PTR [rbp-0x1c]
   0x00000000004005bb <+37>:	add    eax,edx
   0x00000000004005bd <+39>:	pop    rbp
   0x00000000004005be <+40>:	ret    
End of assembler dump.
(gdb) disass main
Dump of assembler code for function main:
   0x00000000004005bf <+0>:	push   rbp
   0x00000000004005c0 <+1>:	mov    rbp,rsp
   0x00000000004005c3 <+4>:	sub    rsp,0x420
   0x00000000004005ca <+11>:	mov    rax,QWORD PTR fs:0x28
   0x00000000004005d3 <+20>:	mov    QWORD PTR [rbp-0x8],rax
   0x00000000004005d7 <+24>:	xor    eax,eax
   0x00000000004005d9 <+26>:	mov    DWORD PTR [rbp-0x414],0x0
   0x00000000004005e3 <+36>:	lea    rdx,[rbp-0x410]
   0x00000000004005ea <+43>:	mov    eax,0x0
   0x00000000004005ef <+48>:	mov    ecx,0x80
   0x00000000004005f4 <+53>:	mov    rdi,rdx
   0x00000000004005f7 <+56>:	rep stos QWORD PTR es:[rdi],rax
   0x00000000004005fa <+59>:	mov    edx,0xa
   0x00000000004005ff <+64>:	mov    esi,0x2
   0x0000000000400604 <+69>:	mov    edi,0x1
   0x0000000000400609 <+74>:	call   0x400596 <foo>
   0x000000000040060e <+79>:	mov    edx,0x2
   0x0000000000400613 <+84>:	mov    esi,0x1
   0x0000000000400618 <+89>:	mov    edi,0x5
   0x000000000040061d <+94>:	call   0x400596 <foo>
   0x0000000000400622 <+99>:	mov    esi,eax
   0x0000000000400624 <+101>:	mov    edi,0x4006d4
   0x0000000000400629 <+106>:	mov    eax,0x0
   0x000000000040062e <+111>:	call   0x400470 <printf@plt>
   0x0000000000400633 <+116>:	mov    eax,0x0
   0x0000000000400638 <+121>:	mov    rcx,QWORD PTR [rbp-0x8]
   0x000000000040063c <+125>:	xor    rcx,QWORD PTR fs:0x28
   0x0000000000400645 <+134>:	je     0x40064c <main+141>
   0x0000000000400647 <+136>:	call   0x400460 <__stack_chk_fail@plt>
   0x000000000040064c <+141>:	leave  
   0x000000000040064d <+142>:	ret    
End of assembler dump.
(gdb) x/s 0x4006d4
0x4006d4:	"%d"
(gdb) 
~~~

### foo
만만한 foo 함수부터 보자!  
일단   
~~~Assembly
   0x000000000040059a <+4>:	mov    DWORD PTR [rbp-0x14],edi
   0x000000000040059d <+7>:	mov    DWORD PTR [rbp-0x18],esi
   0x00000000004005a0 <+10>:	mov    DWORD PTR [rbp-0x1c],edx
~~~
이 부분을 통해 함수의 인자값이 3개라는 것을 알았다.  
그리고 그 다음 줄인  
`   0x00000000004005a3 <+13>:	mov    DWORD PTR [rbp-0x4],0x0`  
얘를 통해 0의 값을 대입한 무언가의 데이터가 있다는 것을 알 수 있다. 0이니까 int라고 치자.

~~~C
#include <stdio.h>

int foo(int i1, int i2, int i3){
     int t = 0;
}
~~~

대충 foo를 만들어냈다! 그럼 이제 그 다음 줄을 보자.
~~~Assembly
   0x00000000004005aa <+20>:	mov    edx,DWORD PTR [rbp-0x14]
   0x00000000004005ad <+23>:	mov    eax,DWORD PTR [rbp-0x18]
   0x00000000004005b0 <+26>:	add    eax,edx
   0x00000000004005b2 <+28>:	mov    DWORD PTR [rbp-0x4],eax
~~~
<+28> 에서 `DWORD PTR [rbp-0x4]` (`int t`) 에 eax의 값을 대입하고 있다.
<+20>, <+23> 에서 eax와 edx 레지스터가 등장하는 것을 보면, 뭔가 변수로 선언하진 않았지만 연산을 하기 위해서 2개의 데이터를 이용했다.  
그리고 걔네들은 `[rbp-0x14]`(`int i1`) `[rbp-0x18]`(`int i2`) 이다. 
현재까지의 foo의 상태를 보자면 이렇게 된다.
~~~C
int foo(int i1, int i2, int i3){
     int t = 0;
     t = i1 + i2;

}
~~~

이제 나에게 남은 어셈블리 코드는 다음과 같다.
~~~Assembly
   0x00000000004005b5 <+31>:	mov    edx,DWORD PTR [rbp-0x4]
   0x00000000004005b8 <+34>:	mov    eax,DWORD PTR [rbp-0x1c]
   0x00000000004005bb <+37>:	add    eax,edx
   0x00000000004005bd <+39>:	pop    rbp
   0x00000000004005be <+40>:	ret    
~~~
심준보 멘토님께서 말씀하시길,
> eax에는 return 값이 들어간다.

따라서 저 코드들은 return 값을 정하기 위한 애들일 것이다.

~~~C
int foo(int i1, int i2, int i3){
     int t = 0;
     t = i1 + i2;
     return t + i3;
}
~~~

### main
으 진짜 여기서 너무 많이 헤맸다..  
다른 부분은 1번과 비슷하니까 그렇다 치구  

~~~Assembly
   0x00000000004005ef <+48>:	mov    ecx,0x80
   0x00000000004005f4 <+53>:	mov    rdi,rdx
   0x00000000004005f7 <+56>:	rep stos QWORD PTR es:[rdi],rax
~~~
도대체 저 `rep stos` 는 뭐하는 애란 말인가!ㅠㅠㅠㅠ
구글이 알려준 답은 다음과 같다  
> REP : 뒤의 스트링 명령을 반복한다.
> stos : 크기에 맞게 rax를 edi가 가리키는 주소에 저장한다.  

사실 나는 이것을 보고 나서도 알지 못했다. 이게..뭘까...../??
고민하느라 2시간 정도를 보내고 나서야 배열을 초기화 하는 것 같다는 느낌을 받았다.
~~~c
   char buf[1024] = {0,}; /* char buf[1024] = {0}; */
~~~
답은 이것이다. 사실 배열 초기화를 저렇게 하는 것은 처음해 보았다...분발하자!  

**정답**
~~~C
#include <stdio.h>


int foo(int n1, int n2, int n3){
	
	int t1 = 0;
	t1 = n1 + n2;
	
	return t1 + n3;
}


int main(){
	
	
	int t1 = 0;
	
	char buf[1024] = {0};
	char *t2 = buf;
		
	foo(1,2,10);	
	printf("%d",foo(5,1,2));

	return 0;
}
~~~
