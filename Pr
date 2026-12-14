1.A LED

#include <reg51.h>

#define DEL 300

void delay(unsigned int time)
{
    unsigned int i, j;

    for(i = 0; i < time; i++)
    {
        for(j = 0; j < 1000; j++);
    }
}

void main(void)
{
    while(1)
    {
        P1 = 0xFF;
        delay(DEL);

        P1 = 0x00;
        delay(DEL);
    }
}



1.B - BCD 

#include <reg51.h>

void delay(unsigned int time)
{
    unsigned int i, j;

    for(i = 0; i < time; i++)
    {
        for(j = 0; j < 1000; j++);
    }
}

void main(void)
{
    unsigned char count[] = {
        0x00, 0x01, 0x02, 0x03, 0x04,
        0x05, 0x06, 0x07, 0x08, 0x09
    };

    unsigned int x;

    P1 = 0x00;

    while(1)
    {
        for(x = 0; x < 10; x++)
        {
            P1 = count[x];
            delay(1000);
        }
    }
} 




TRIANGULAR WAVE FORM

#include <REG51.h>

void delay_ramp(unsigned int time)
{
    unsigned int i, j;

    for(i = time; i > 0; i--)
    {
        for(j = 0; j < 10; j++);
    }
}

void send_dac(unsigned int dat)
{
    P2 = dat;
}

void main(void)
{
    unsigned int a;

    while(1)
    {
        // Rising ramp
        for(a = 0x00; a < 0xFF; a++)
        {
            send_dac(a);
            delay_ramp(1);
        }

        // Falling ramp
        for(a = 0xFF; a > 0; a--)
        {
            send_dac(a);
            delay_ramp(1);
        }
    }
}




//Stepper moter//

#include <reg51.h>

void delay(unsigned char t)
{
    unsigned int i;

    for(i = 0; i < t; i++);
}

void main(void)
{
    while(1)
    {
        P1 = 0x01;
        delay(100);

        P1 = 0x02;
        delay(100);

        P1 = 0x04;
        delay(100);

        P1 = 0x08;
        delay(100);
    }
}





4. LED Blinking and LED Rolling (Experiment
4A)

#include <lpc214x.h>
#define LED0 12
void delay(unsigned int time)
{
 unsigned int i, j;
 for(i = 0; i < time; i++)
 {
 for(j = 0; j < 5000; j++);
 }
}
int main(void)
{
 int i, j;
 PINSEL0 = 0x00000000;
 IODIR0 = 0x000FF000;
 while(1)
 {
 for(i = 0; i < 4; i++)
 {
 IOSET0 = 0x000FF000;
 delay(150);
 IOCLR0 = 0x000FF000;
 delay(150);
 }
 for(i = 0; i < 4; i++)
 {
 for(j = 0; j < 8; j++)
 {
 IOCLR0 = 0x000FF000;
 IOSET0 = 1 << (LED0 + j);
 delay(50);
 }
 for(j = 7; j >= 0; j--)
 {
 IOCLR0 = 0x000FF000;
 IOSET0 = 1 << (LED0 + j);
 delay(50);
 }
 }
 }
 return 0;
}







//2. LCD Interfacing – Display Two Strings//
(Experiment 5A)

#include <lpc214x.h>
#define RS (1 << 20)
#define EN (1 << 21)
#define LCD_DATA 0x000FF000
void delay(unsigned int time)
{
 unsigned int i, j;
 for(i = 0; i < time; i++)
 for(j = 0; j < 5000; j++);
}
void LCD_data(unsigned char ch)
{
 IOCLR0 = LCD_DATA;
 IOSET0 = ((unsigned int)ch << 12)
& LCD_DATA;
 IOSET1 = RS;
 IOSET1 = EN;
 delay(100);
 IOCLR1 = EN;
 delay(10);
}
void LCD_cmd(unsigned char ch)
{
 IOCLR0 = LCD_DATA;
 IOSET0 = ((unsigned int)ch << 12)
& LCD_DATA;
 IOCLR1 = RS;
 IOSET1 = EN;
 delay(100);
 IOCLR1 = EN;
 delay(10);
}
void LCD_init(void)
{
 PINSEL0 = 0x00000000;
 PINSEL1 &= ~0x000000FF;
 IODIR0 |= LCD_DATA;
 IODIR1 |= RS | EN;
 IOCLR1 = RS | EN;
 delay(100);
 LCD_cmd(0x38);
 LCD_cmd(0x06);
 LCD_cmd(0x0C);
 LCD_cmd(0x01);
 delay(100);
}
int main(void)
{
 unsigned char *ch1 = "SCOE";
 unsigned char *ch2 = "E&TC
304B003";
 LCD_init();
 LCD_cmd(0x80);
 while(*ch1)
 {
 LCD_data(*ch1++);
 }
 LCD_cmd(0xC0);
 while(*ch2)
 {
 LCD_data(*ch2++);
 }
 while(1);
 return 0;
}




3. LCD Interfacing with Keyboard – Display
Key Pressed(EXP-5B)


#include <lpc214x.h>
#define RS (1 << 20)
#define EN (1 << 21)
#define LCD_DATA 0x000FF000
#define COL_MASK 0x000000F0
#define ROW_MASK 0x00000F00
unsigned int COL[] = {4, 5, 6, 7};
unsigned char KeyCodes[] = {
 '1', '4', '7', '*',
 '2', '5', '8', '0',
 '3', '6', '9', '#',
 'A', 'B', 'C', 'D'
};
void delay(unsigned int time)
{
 unsigned int i, j;
 for(i = 0; i < time; i++)
 for(j = 0; j < 10000; j++);
}
void LCD_data(unsigned char ch)
{
 IOCLR0 = LCD_DATA;
 IOSET0 = ((unsigned int)ch << 12)
& LCD_DATA;
 IOSET1 = RS;
 IOSET1 = EN;
 delay(100);
 IOCLR1 = EN;
 delay(10);
}
void LCD_cmd(unsigned char ch)
{
 IOCLR0 = LCD_DATA;
 IOSET0 = ((unsigned int)ch << 12)
& LCD_DATA;
 IOCLR1 = RS;
 IOSET1 = EN;
 delay(100);
 IOCLR1 = EN;
 delay(10);
}
void LCD_init(void)
{
 PINSEL0 = 0x00000000;
 PINSEL1 &= ~0x000000FF;
 IODIR0 |= LCD_DATA;
 IODIR1 |= RS | EN;
 IOCLR1 = RS | EN;
 delay(100);
 LCD_cmd(0x38);
 LCD_cmd(0x06);
 LCD_cmd(0x0C);
 LCD_cmd(0x01);
}
unsigned char GetKey(unsigned char
*Key)
{
 unsigned int col, row, rowdata;
 for(col = 0; col < 4; col++)
 {
 IOSET0 = COL_MASK;
 IOCLR0 = 1 << COL[col];
 delay(2);
 rowdata = (IOPIN0 >> 8) & 0x0F;
 if(rowdata != 0x0F)
 {
 delay(2);
 rowdata = (IOPIN0 >> 8) &
0x0F;
 if(rowdata != 0x0F)
 {
 for(row = 0; row < 4; row++)
 {
 if((rowdata & (1 << row))
== 0)
 {
 *Key = KeyCodes[(col *
4) + row];
 while(((IOPIN0 >> 8) &
0x0F) != 0x0F)
 delay(2);
 IOSET0 = COL_MASK;
 return 1;
 }
 }
 }
 }
 }
 IOSET0 = COL_MASK;
 return 0;
}
int main(void)
{
 unsigned char keycode;
 unsigned char *ch = "Key Pressed
->";
 LCD_init();
 IODIR0 |= COL_MASK | LCD_DATA;
 IODIR0 &= ~ROW_MASK;
 IOSET0 = COL_MASK;
 while(*ch)
 {
 LCD_data(*ch++);
 }
 while(1)
 {
 if(GetKey(&keycode))
 {
 LCD_cmd(0xC4);
 LCD_data(keycode);
 delay(100);
 }
 }
 return 0;
}




4. UART Communication – Receive and
Transmit String (Practical 7A and 7B)


#include <lpc214x.h>
#include <stdio.h>
void UartInit(void)
{
 PINSEL0 = (PINSEL0 & ~0x000F000F)
| 0x00050005;
 U0LCR = 0x83;
 U0DLM = 0x00;
 U0DLL = 97;
 U0LCR = 0x03;
 U1LCR = 0x83;
 U1DLM = 0x00;
 U1DLL = 97;
 U1LCR = 0x03;
}
unsigned char UART1_GetChar(void)
{
 while(!(U1LSR & 0x01));
 return U1RBR;
}
unsigned char UART0_PutChar(unsigned
char Ch)
{
 while(!(U0LSR & 0x20));
 U0THR = Ch;
 return Ch;
}
void UART0_PutS(unsigned char *Ch)
{
 while(*Ch)
 {
 UART0_PutChar(*Ch++);
 }
}
int main(void)
{
 unsigned int i = 0;
 unsigned char ch;
 unsigned char temp[100];
 UartInit();
 while(1)
 {
 ch = UART1_GetChar();
 if(ch == '$')
 {
 i = 0;
 while(1)
 {
 ch = UART1_GetChar();
 if(ch == '*')
 break;
 if(i < 99)
 {
 temp[i++] = ch;
  }
 }
 temp[i] = '\0';
 UART0_PutS(temp);
 }
 }
 return 0;
}
