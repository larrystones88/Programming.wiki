#include <iostream>
#include <cstring>
#include <stdio.h>
#include <stdlib.h>
using namespace std;

void getHexArray(unsigned char *hex, char* str)
{
     int length = strlen(str);
	 for(int i = 0, j = 0; i< length && j<(length/2);i+=2,j++)
       {
              if(str[i] >= 0x30 && str[i] <= 0x39)
              {
                     hex[j] = (str[i] & 0x0F) <<4;
	        }
	        else if(str[i] >= 0x41 && str[i] <= 0x46)
              {
                    hex[j] = (0xA + str[i] -0x41)<<4;
		  }

		  if(str[i+1] >= 0x30 && str[i+1] <= 0x39)
              {
                     hex[j] += str[i+1] & 0x0F;
	        }
	        else if(str[i+1] >= 0x41 && str[i+1] <= 0x46)
              {
                    hex[j] += 0xA + str[i+1] -0x41;
		  }
	 }

}

int main() {
    char input_str[20];
    unsigned char input_hex[20];
    int input_num = 0;
    scanf("%s", input_str);
    printf("%s", input_str);
    short x =0;
    scanf("%x",(unsigned int*)&x);
    printf("get number:0x%x",x);
    getHexArray(input_hex,input_str);

}