# EXPT 1: Computation-of-DFT-using-direct-method

## AIM
To perform and verify DFT using direct method by SCILAB.
## APPARATUS REQUIRED
PC installed with SCILAB
## PROGRAM .
### DFT DIRECT METHOD

clc;
clear;
close;

xn = [1 2 3 4 4 3 2 1];

N = length(xn);
n = 0:N-1;
j = sqrt(-1);

subplot(3,1,1);
plot2d3(n,xn);
xlabel('Time n');
ylabel('Amplitude');
title('Input Sequence');

// DFT using Direct Method
Xk = zeros(1,N);

for k = 0:N-1
    for n = 0:N-1
        Xk(k+1) = Xk(k+1) + xn(n+1)*exp(-j*2*%pi*k*n/N);
    end
end

k = 0:N-1;

// Magnitude Spectrum
magnitude = abs(Xk);

subplot(3,1,2);
plot2d3(k,magnitude);
xlabel('Frequency k');
ylabel('Magnitude');
title('Magnitude Spectrum');

// Phase Spectrum
phase = atan(imag(Xk),real(Xk));

subplot(3,1,3);
plot2d3(k,phase);
xlabel('Frequency k');
ylabel('Phase (Radians)');
title('Phase Spectrum');


### CALCULATIONS:
<img width="1599" height="899" alt="image" src="https://github.com/user-attachments/assets/092d5327-02f4-4e4a-80bb-164599fd559d" />
<img width="1599" height="899" alt="image" src="https://github.com/user-attachments/assets/7243cf09-f67d-4f03-b4f5-f5a21fa15b24" />


### SAMPLE OUTPUT:
<img width="1600" height="1558" alt="image" src="https://github.com/user-attachments/assets/6a6e9246-42b3-4d57-bbc2-c6617d2810c7" />



## RESULT:
Thus,  DFT using direct method for two given sequences were performed and its result was verified.

