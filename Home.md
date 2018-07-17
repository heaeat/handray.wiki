About how I solved problem  
# Index
* [re1](#re1)
* [re2](#re2)
* [re3](#re3)
* [re4](#re4)
* [re5](#re5)

# re1  
**문제**
~~~
(gdb) disass main
Dump of assembler code for function main:
   0x0000000000400596 <+0>:	push   rbp
   0x0000000000400597 <+1>:	mov    rbp,rsp
   0x000000000040059a <+4>:	sub    rsp,0x420
   0x00000000004005a1 <+11>:	mov    DWORD PTR [rbp-0x414],edi
   0x00000000004005a7 <+17>:	mov    QWORD PTR [rbp-0x420],rsi
   0x00000000004005ae <+24>:	mov    rax,QWORD PTR fs:0x28
   0x00000000004005b7 <+33>:	mov    QWORD PTR [rbp-0x8],rax
   0x00000000004005bb <+37>:	xor    eax,eax
   0x00000000004005bd <+39>:	mov    rax,QWORD PTR [rbp-0x420]
   0x00000000004005c4 <+46>:	add    rax,0x8
   0x00000000004005c8 <+50>:	mov    rdx,QWORD PTR [rax]
   0x00000000004005cb <+53>:	lea    rax,[rbp-0x410]
   0x00000000004005d2 <+60>:	mov    rsi,rdx
   0x00000000004005d5 <+63>:	mov    rdi,rax
   0x00000000004005d8 <+66>:	call   0x400460 <strcpy@plt>
   0x00000000004005dd <+71>:	mov    eax,0x0
   0x00000000004005e2 <+76>:	mov    rcx,QWORD PTR [rbp-0x8]
   0x00000000004005e6 <+80>:	xor    rcx,QWORD PTR fs:0x28
   0x00000000004005ef <+89>:	je     0x4005f6 <main+96>
   0x00000000004005f1 <+91>:	call   0x400470 <__stack_chk_fail@plt>
   0x00000000004005f6 <+96>:	leave  
   0x00000000004005f7 <+97>:	ret    
End of assembler dump.
~~~

우선 프롤로그와 에필로그를 날려준다!  
`   0x000000000040059a <+4>:	sub    rsp,0x420` 를 보고 0x420 크기만큼 메모리를 할당 받았다는 것을 알 수 있다.

그 뒤로 특이해 보이는건 `   0x00000000004005d8 <+66>:	call   0x400460 <strcpy@plt>`  
strcpy를 위한 header를 추가해 준다 (string.h)  
strcpy를 써야하니까 저 0x420은 char형의 데이터로 되어있을 것이다.


~~~
#include <stdio.h>
#include <string.h>

int main(int argc, char *argv[]){
	char buf[1024];

	return 0;
}
~~~

또 `   0x00000000004005d2 <+60>:	mov    rsi,rdx` `0x00000000004005d5 <+63>:	mov    rdi,rax`은 strcpy를 위한 인자값이다. `rax`와 `rdx`에는 뭐가 들어 있을까?
`rax`에는 `char *argv[]`의 값이 들어있다.

# re2
**문제**
~~~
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
# re3
**문제**
~~~
(gdb) disass main
Dump of assembler code for function main:
   0x0000000000400566 <+0>:	push   rbp
   0x0000000000400567 <+1>:	mov    rbp,rsp
   0x000000000040056a <+4>:	sub    rsp,0x20
   0x000000000040056e <+8>:	mov    DWORD PTR [rbp-0x14],edi
   0x0000000000400571 <+11>:	mov    QWORD PTR [rbp-0x20],rsi
   0x0000000000400575 <+15>:	mov    DWORD PTR [rbp-0x8],0x0
   0x000000000040057c <+22>:	mov    DWORD PTR [rbp-0x4],0x0
   0x0000000000400583 <+29>:	cmp    DWORD PTR [rbp-0x14],0x2
   0x0000000000400587 <+33>:	je     0x400593 <main+45>
   0x0000000000400589 <+35>:	mov    edi,0x0
   0x000000000040058e <+40>:	call   0x400450 <exit@plt>
   0x0000000000400593 <+45>:	mov    DWORD PTR [rbp-0x8],0x1
   0x000000000040059a <+52>:	jmp    0x4005cb <main+101>
   0x000000000040059c <+54>:	mov    DWORD PTR [rbp-0x4],0x1
   0x00000000004005a3 <+61>:	jmp    0x4005c1 <main+91>
   0x00000000004005a5 <+63>:	mov    eax,DWORD PTR [rbp-0x8]
   0x00000000004005a8 <+66>:	imul   eax,DWORD PTR [rbp-0x4]
   0x00000000004005ac <+70>:	mov    esi,eax
   0x00000000004005ae <+72>:	mov    edi,0x400664
   0x00000000004005b3 <+77>:	mov    eax,0x0
   0x00000000004005b8 <+82>:	call   0x400430 <printf@plt>
   0x00000000004005bd <+87>:	add    DWORD PTR [rbp-0x4],0x1
   0x00000000004005c1 <+91>:	cmp    DWORD PTR [rbp-0x4],0x9
   0x00000000004005c5 <+95>:	jle    0x4005a5 <main+63>
   0x00000000004005c7 <+97>:	add    DWORD PTR [rbp-0x8],0x1
   0x00000000004005cb <+101>:	cmp    DWORD PTR [rbp-0x8],0x9
   0x00000000004005cf <+105>:	jle    0x40059c <main+54>
   0x00000000004005d1 <+107>:	mov    eax,0x0
   0x00000000004005d6 <+112>:	leave  
   0x00000000004005d7 <+113>:	ret    
End of assembler dump.
(gdb) x/s 0x400664
0x400664:       "%d\n"
~~~
# re4
**문제**
~~~
(gdb) disass main
Dump of assembler code for function main:
   0x00000000004005ba <+0>:	push   rbp
   0x00000000004005bb <+1>:	mov    rbp,rsp
   0x00000000004005be <+4>:	mov    edi,0xa
   0x00000000004005c3 <+9>:	call   0x400566 <foo>
   0x00000000004005c8 <+14>:	mov    esi,eax
   0x00000000004005ca <+16>:	mov    edi,0x400664
   0x00000000004005cf <+21>:	mov    eax,0x0
   0x00000000004005d4 <+26>:	call   0x400430 <printf@plt>
   0x00000000004005d9 <+31>:	mov    eax,0x0
   0x00000000004005de <+36>:	pop    rbp
   0x00000000004005df <+37>:	ret    
End of assembler dump.
(gdb) disas foo
Dump of assembler code for function foo:
   0x0000000000400566 <+0>:	push   rbp
   0x0000000000400567 <+1>:	mov    rbp,rsp
   0x000000000040056a <+4>:	push   rbx
   0x000000000040056b <+5>:	sub    rsp,0x18
   0x000000000040056f <+9>:	mov    DWORD PTR [rbp-0x14],edi
   0x0000000000400572 <+12>:	cmp    DWORD PTR [rbp-0x14],0x0
   0x0000000000400576 <+16>:	jns    0x400582 <foo+28>
   0x0000000000400578 <+18>:	mov    edi,0x0
   0x000000000040057d <+23>:	call   0x400450 <exit@plt>
   0x0000000000400582 <+28>:	cmp    DWORD PTR [rbp-0x14],0x1
   0x0000000000400586 <+32>:	je     0x40058e <foo+40>
   0x0000000000400588 <+34>:	cmp    DWORD PTR [rbp-0x14],0x2
   0x000000000040058c <+38>:	jne    0x400595 <foo+47>
   0x000000000040058e <+40>:	mov    eax,0x1
   0x0000000000400593 <+45>:	jmp    0x4005b3 <foo+77>
   0x0000000000400595 <+47>:	mov    eax,DWORD PTR [rbp-0x14]
   0x0000000000400598 <+50>:	sub    eax,0x1
   0x000000000040059b <+53>:	mov    edi,eax
   0x000000000040059d <+55>:	call   0x400566 <foo>
   0x00000000004005a2 <+60>:	mov    ebx,eax
   0x00000000004005a4 <+62>:	mov    eax,DWORD PTR [rbp-0x14]
   0x00000000004005a7 <+65>:	sub    eax,0x2
   0x00000000004005aa <+68>:	mov    edi,eax
   0x00000000004005ac <+70>:	call   0x400566 <foo>
   0x00000000004005b1 <+75>:	add    eax,ebx
   0x00000000004005b3 <+77>:	add    rsp,0x18
   0x00000000004005b7 <+81>:	pop    rbx
   0x00000000004005b8 <+82>:	pop    rbp
   0x00000000004005b9 <+83>:	ret    
End of assembler dump.
(gdb) x/s 0x400664
0x400664:	"%d\n"
~~~
# re5
**문제**
~~~
(gdb) disass main
Dump of assembler code for function main:
   0x00000000004006f9 <+0>:	push   rbp
   0x00000000004006fa <+1>:	mov    rbp,rsp
   0x00000000004006fd <+4>:	sub    rsp,0x20
   0x0000000000400701 <+8>:	mov    rax,QWORD PTR fs:0x28
   0x000000000040070a <+17>:	mov    QWORD PTR [rbp-0x8],rax
   0x000000000040070e <+21>:	xor    eax,eax
   0x0000000000400710 <+23>:	lea    rax,[rbp-0x20]
   0x0000000000400714 <+27>:	mov    rdi,rax
   0x0000000000400717 <+30>:	call   0x4005d6 <list_init>
   0x000000000040071c <+35>:	lea    rax,[rbp-0x20]
   0x0000000000400720 <+39>:	mov    esi,0x1
   0x0000000000400725 <+44>:	mov    rdi,rax
   0x0000000000400728 <+47>:	call   0x4005fc <list_add_to_tail>
   0x000000000040072d <+52>:	lea    rax,[rbp-0x20]
   0x0000000000400731 <+56>:	mov    esi,0x2
   0x0000000000400736 <+61>:	mov    rdi,rax
   0x0000000000400739 <+64>:	call   0x4005fc <list_add_to_tail>
   0x000000000040073e <+69>:	lea    rax,[rbp-0x20]
   0x0000000000400742 <+73>:	mov    esi,0x3
   0x0000000000400747 <+78>:	mov    rdi,rax
   0x000000000040074a <+81>:	call   0x4005fc <list_add_to_tail>
   0x000000000040074f <+86>:	lea    rax,[rbp-0x20]
   0x0000000000400753 <+90>:	mov    rdi,rax
   0x0000000000400756 <+93>:	call   0x4006b3 <list_printall>
   0x000000000040075b <+98>:	mov    eax,0x0
   0x0000000000400760 <+103>:	mov    rdx,QWORD PTR [rbp-0x8]
   0x0000000000400764 <+107>:	xor    rdx,QWORD PTR fs:0x28
   0x000000000040076d <+116>:	je     0x400774 <main+123>
   0x000000000040076f <+118>:	call   0x400490 <__stack_chk_fail@plt>
   0x0000000000400774 <+123>:	leave  
   0x0000000000400775 <+124>:	ret    
End of assembler dump.
(gdb) disass list_init 
Dump of assembler code for function list_init:
   0x00000000004005d6 <+0>:	push   rbp
   0x00000000004005d7 <+1>:	mov    rbp,rsp
   0x00000000004005da <+4>:	mov    QWORD PTR [rbp-0x8],rdi
   0x00000000004005de <+8>:	mov    rax,QWORD PTR [rbp-0x8]
   0x00000000004005e2 <+12>:	mov    QWORD PTR [rax+0x8],0x0
   0x00000000004005ea <+20>:	mov    rax,QWORD PTR [rbp-0x8]
   0x00000000004005ee <+24>:	mov    rdx,QWORD PTR [rax+0x8]
   0x00000000004005f2 <+28>:	mov    rax,QWORD PTR [rbp-0x8]
   0x00000000004005f6 <+32>:	mov    QWORD PTR [rax],rdx
   0x00000000004005f9 <+35>:	nop
   0x00000000004005fa <+36>:	pop    rbp
   0x00000000004005fb <+37>:	ret    
End of assembler dump.
(gdb) disassemble list_add_to_tail 
Dump of assembler code for function list_add_to_tail:
   0x00000000004005fc <+0>:	push   rbp
   0x00000000004005fd <+1>:	mov    rbp,rsp
   0x0000000000400600 <+4>:	push   rbx
   0x0000000000400601 <+5>:	sub    rsp,0x18
   0x0000000000400605 <+9>:	mov    QWORD PTR [rbp-0x18],rdi
   0x0000000000400609 <+13>:	mov    DWORD PTR [rbp-0x1c],esi
   0x000000000040060c <+16>:	mov    rax,QWORD PTR [rbp-0x18]
   0x0000000000400610 <+20>:	mov    rax,QWORD PTR [rax+0x8]
   0x0000000000400614 <+24>:	test   rax,rax
   0x0000000000400617 <+27>:	jne    0x40065c <list_add_to_tail+96>
   0x0000000000400619 <+29>:	mov    edi,0x10
   0x000000000040061e <+34>:	call   0x4004c0 <malloc@plt>
   0x0000000000400623 <+39>:	mov    rdx,rax
   0x0000000000400626 <+42>:	mov    rax,QWORD PTR [rbp-0x18]
   0x000000000040062a <+46>:	mov    QWORD PTR [rax+0x8],rdx
   0x000000000040062e <+50>:	mov    rax,QWORD PTR [rbp-0x18]
   0x0000000000400632 <+54>:	mov    rax,QWORD PTR [rax+0x8]
   0x0000000000400636 <+58>:	mov    edx,DWORD PTR [rbp-0x1c]
   0x0000000000400639 <+61>:	mov    DWORD PTR [rax],edx
   0x000000000040063b <+63>:	mov    rax,QWORD PTR [rbp-0x18]
   0x000000000040063f <+67>:	mov    rax,QWORD PTR [rax+0x8]
   0x0000000000400643 <+71>:	mov    QWORD PTR [rax+0x8],0x0
   0x000000000040064b <+79>:	mov    rax,QWORD PTR [rbp-0x18]
   0x000000000040064f <+83>:	mov    rdx,QWORD PTR [rax+0x8]
   0x0000000000400653 <+87>:	mov    rax,QWORD PTR [rbp-0x18]
   0x0000000000400657 <+91>:	mov    QWORD PTR [rax],rdx
   0x000000000040065a <+94>:	jmp    0x4006ab <list_add_to_tail+175>
   0x000000000040065c <+96>:	mov    rax,QWORD PTR [rbp-0x18]
   0x0000000000400660 <+100>:	mov    rbx,QWORD PTR [rax+0x8]
   0x0000000000400664 <+104>:	mov    edi,0x10
   0x0000000000400669 <+109>:	call   0x4004c0 <malloc@plt>
   0x000000000040066e <+114>:	mov    QWORD PTR [rbx+0x8],rax
   0x0000000000400672 <+118>:	mov    rax,QWORD PTR [rbp-0x18]
   0x0000000000400676 <+122>:	mov    rax,QWORD PTR [rax+0x8]
   0x000000000040067a <+126>:	mov    rax,QWORD PTR [rax+0x8]
   0x000000000040067e <+130>:	mov    edx,DWORD PTR [rbp-0x1c]
   0x0000000000400681 <+133>:	mov    DWORD PTR [rax],edx
   0x0000000000400683 <+135>:	mov    rax,QWORD PTR [rbp-0x18]
   0x0000000000400687 <+139>:	mov    rax,QWORD PTR [rax+0x8]
   0x000000000040068b <+143>:	mov    rax,QWORD PTR [rax+0x8]
   0x000000000040068f <+147>:	mov    QWORD PTR [rax+0x8],0x0
   0x0000000000400697 <+155>:	mov    rax,QWORD PTR [rbp-0x18]
   0x000000000040069b <+159>:	mov    rax,QWORD PTR [rax+0x8]
   0x000000000040069f <+163>:	mov    rdx,QWORD PTR [rax+0x8]
   0x00000000004006a3 <+167>:	mov    rax,QWORD PTR [rbp-0x18]
   0x00000000004006a7 <+171>:	mov    QWORD PTR [rax+0x8],rdx
   0x00000000004006ab <+175>:	nop
   0x00000000004006ac <+176>:	add    rsp,0x18
   0x00000000004006b0 <+180>:	pop    rbx
---Type <return> to continue, or q <return> to quit---
   0x00000000004006b1 <+181>:	pop    rbp
   0x00000000004006b2 <+182>:	ret    
End of assembler dump.
(gdb) disass list_printall 
Dump of assembler code for function list_printall:
   0x00000000004006b3 <+0>:	push   rbp
   0x00000000004006b4 <+1>:	mov    rbp,rsp
   0x00000000004006b7 <+4>:	sub    rsp,0x20
   0x00000000004006bb <+8>:	mov    QWORD PTR [rbp-0x18],rdi
   0x00000000004006bf <+12>:	mov    rax,QWORD PTR [rbp-0x18]
   0x00000000004006c3 <+16>:	mov    rax,QWORD PTR [rax]
   0x00000000004006c6 <+19>:	mov    QWORD PTR [rbp-0x8],rax
   0x00000000004006ca <+23>:	jmp    0x4006ef <list_printall+60>
   0x00000000004006cc <+25>:	mov    rax,QWORD PTR [rbp-0x8]
   0x00000000004006d0 <+29>:	mov    eax,DWORD PTR [rax]
   0x00000000004006d2 <+31>:	mov    esi,eax
   0x00000000004006d4 <+33>:	mov    edi,0x400804
   0x00000000004006d9 <+38>:	mov    eax,0x0
   0x00000000004006de <+43>:	call   0x4004a0 <printf@plt>
   0x00000000004006e3 <+48>:	mov    rax,QWORD PTR [rbp-0x8]
   0x00000000004006e7 <+52>:	mov    rax,QWORD PTR [rax+0x8]
   0x00000000004006eb <+56>:	mov    QWORD PTR [rbp-0x8],rax
   0x00000000004006ef <+60>:	cmp    QWORD PTR [rbp-0x8],0x0
   0x00000000004006f4 <+65>:	jne    0x4006cc <list_printall+25>
   0x00000000004006f6 <+67>:	nop
   0x00000000004006f7 <+68>:	leave  
   0x00000000004006f8 <+69>:	ret    
End of assembler dump.
(gdb) x/s 0x400804
0x400804:	"%d\n"
(gdb) 
~~~
