# EXP 2 : Linear and Circular Convolution

## AIM: 

 To perform Linear and Circular Convolution for two given sequence using SCILAB. 

## APPARATUS REQUIRED: 
PC installed with SCILAB. 

## PROGRAM (Linear Convolution): 
~~~scilab

clc;
clear;
close;

// Linear Convolution

x = [1 2 3];
h = [4 5 6];

y = convol(x,h);

disp("Input Sequence x:");
disp(x);

disp("Input Sequence h:");
disp(h);

disp("Linear Convolution Output:");
disp(y);

n = 0:length(y)-1;

plot2d3(n,y);
xlabel("n");
ylabel("Amplitude");
title("Linear Convolution");
xgrid();
~~~
## PROGRAM (Circular Convolution): 

~~~scilab
clc;
clear;
close;

// Circular Convolution

x = [1 2 3];
h = [4 5 6];

N = length(x);

y = zeros(1,N);

for n = 0:N-1
    for k = 0:N-1
        m = modulo(n-k,N);
        y(n+1) = y(n+1) + x(k+1)*h(m+1);
    end
end

disp("Input Sequence x:");
disp(x);

disp("Input Sequence h:");
disp(h);

disp("Circular Convolution Output:");
disp(y);

n = 0:N-1;

plot2d3(n,y);
xlabel("n");
ylabel("Amplitude");
title("Circular Convolution");
xgrid();
~~~
## OUTPUT (Linear Convolution): 
<img width="471" height="319" alt="image" src="https://github.com/user-attachments/assets/1e59673d-d118-45cb-86a6-b4c283695165" />

## OUTPUT (Circular Convolution): 
<img width="480" height="320" alt="image" src="https://github.com/user-attachments/assets/3ba2ec86-71f8-4619-a0b4-995b64dceaa4" />

## RESULT: 
Thus, Linear and Circular Convolution were successfully performed for the given sequences using SCILAB.

You can use your screenshot directly in your practical record. No changes are required!
