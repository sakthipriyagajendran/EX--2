# EX--2
# EXP 2 : Linear and Circular Convolution

## AIM: 

 To perform Linear and Circular Convolution for two given sequence using SCILAB. 

## APPARATUS REQUIRED: 
PC installed with SCILAB. 

## PROGRAM (Linear Convolution): 

// Linear Convolution

```
clc;
clear;

x = input("Enter first sequence x(n): ");
h = input("Enter second sequence h(n): ");

N1 = length(x);
N2 = length(h);
N = N1 + N2 - 1;

y = zeros(1, N);

for n = 1:N
    for k = 1:N1
        j = n - k + 1;
        if j >= 1 & j <= N2 then
            y(n) = y(n) + x(k) * h(j);
        end
    end
end

disp("Linear convolution using formula:");
disp(y);
```
## PROGRAM (Circular Convolution): 
```
// Circular Convolution
clc;
clear;

x = input("Enter first sequence x(n): ");
h = input("Enter second sequence h(n): ");

N1 = length(x);
N2 = length(h);
N = max(N1, N2);

x = [x, zeros(1, N-N1)];
h = [h, zeros(1, N-N2)];

y = zeros(1, N);

for n = 0:N-1
    for k = 0:N-1
        j = modulo(n-k, N);
        y(n+1) = y(n+1) + x(k+1)*h(j+1);
    end
end

disp("Circular Convolution Output:");
disp(y);
```
## OUTPUT (Linear Convolution): 
<img width="1600" height="843" alt="image" src="https://github.com/user-attachments/assets/60b090f9-0a18-4805-b5bc-2e36dd021121" />

## OUTPUT (Circular Convolution): 
<img width="1599" height="850" alt="image" src="https://github.com/user-attachments/assets/8fc94de1-de39-4a93-b59e-232aed0953cd" />

## RESULT: 
Linear and Circular Convolution are successfully executed in scilab
