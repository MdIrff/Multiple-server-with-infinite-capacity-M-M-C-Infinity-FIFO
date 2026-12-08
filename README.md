# EXPERIMENT 5: MULTIPLE SERVER WITH INFINITE CAPACITY – (M/M/c): (∞/FIFO)

**Date:** 25/11/2026

## AIM

To find:

1. Average number of materials in the system.
2. Average number of materials in the conveyor.
3. Waiting time of each material in the system.
4. Waiting time of each material in the conveyor.

The arrival of materials follows a Poisson process with a mean inter-arrival time of 10 seconds. The service time of two lathe machines follows an exponential distribution with a mean service time of 1 second, and the average service time of the robot is 7 seconds.

## SOFTWARE REQUIRED

- Visual Components
- Python

## THEORY

Queuing problems are among the most frequently encountered problems in everyday life. Examples include queues at cafeterias, libraries, and banks.

Common to all these situations are the arrivals of objects requiring service and the delays that occur when the service mechanism is busy.

Waiting lines cannot be eliminated completely, but suitable techniques can be used to reduce the waiting time of an object in the system. A long waiting line may result in the loss of customers to an organization.

Waiting time can be reduced by providing additional service facilities, but this may result in an increase in the idle time of the service mechanisms.

In a multiple-server queuing system, more than one service facility is available to serve arriving objects. The system is represented by **M/M/c**, where:

- **M:** Markovian (Poisson) arrival process.
- **M:** Exponential service-time distribution.
- **c:** Number of service centres.
- **∞:** Infinite queue capacity.
- **FIFO:** First In, First Out service discipline.

## PROCEDURE

1. Calculate the traffic intensity:

   \[
   \rho=\frac{\lambda}{c\mu}
   \]

2. Calculate the probability that the system is empty:

   \[
   P_0=\left[\sum_{n=0}^{c-1}\frac{(\lambda/\mu)^n}{n!}
   +\frac{1}{c!}\left(\frac{\lambda}{\mu}\right)^c
   \frac{1}{1-\rho}\right]^{-1}
   \]

3. Calculate the average number of objects in the queue:

   \[
   L_q=\frac{P_0}{c!}\cdot\frac{1}{c}
   \left(\frac{\lambda}{\mu}\right)^{c+1}
   \frac{1}{(1-\rho)^2}
   \]

4. Calculate the average number of objects in the system:

   \[
   L_s=L_q+\frac{\lambda}{\mu}
   \]

5. Calculate the average waiting time in the system:

   \[
   W_s=\frac{L_s}{\lambda}
   \]

6. Calculate the average waiting time in the queue:

   \[
   W_q=\frac{L_q}{\lambda}
   \]

Where:

- \(\lambda\) = Mean arrival rate.
- \(\mu\) = Mean service rate of each server.
- \(c\) = Number of service centres.
- \(\rho\) = Traffic intensity.
- \(P_0\) = Probability that the system is empty.
- \(L_s\) = Average number of objects in the system.
- \(L_q\) = Average number of objects in the queue.
- \(W_s\) = Average time spent in the system.
- \(W_q\) = Average waiting time in the queue.

## PROGRAM

```python
import math

arr_time = float(input("Enter the mean inter arrival time of objects from Feeder (in secs): "))
ser_time = float(input("Enter the mean inter service time of Lathe Machine (in secs): "))
Robot_time = float(input("Enter the Additional time taken for the Robot (in secs): "))
c = int(input("Number of service centre : "))

lam = 1 / arr_time
mu = 1 / (ser_time + Robot_time)

print("--------------------------------------------------------------")
print("Multiple Server with Infinite Capacity - (M/M/c):(oo/FIFO)")
print("--------------------------------------------------------------")

print("The mean arrival rate per second : %0.2f " % lam)
print("The mean service rate per second : %0.2f " % mu)

rho = lam / (c * mu)

sum = (lam / mu) ** c * (1 / (1 - rho)) / math.factorial(c)

for i in range(0, c):
    sum = sum + (lam / mu) ** i / math.factorial(i)

P0 = 1 / sum

if (rho < 1):
    Lq = (P0 / math.factorial(c)) * (1 / c) * (lam / mu) ** (c + 1) / (1 - rho) ** 2
    Ls = Lq + lam / mu
    Ws = Ls / lam
    Wq = Lq / lam

    print("Average number of objects in the system : %0.2f " % Ls)
    print("Average number of objects in the conveyor : %0.2f " % Lq)
    print("Average waiting time of an object in the system : %0.2f secs" % Ws)
    print("Average waiting time of an object in the conveyor : %0.2f secs" % Wq)
    print("Probability that the system is busy : %0.2f " % rho)
    print("Probability that the system is empty : %0.2f " % (1 - rho))

else:
    print("Warning! Objects Over flow will happen in the conveyor")

print("--------------------------------------------------------------")
```

## OUTPUT

**Sample Input:**

```text
Enter the mean inter arrival time of objects from Feeder (in secs): 10
Enter the mean inter service time of Lathe Machine (in secs): 1
Enter the Additional time taken for the Robot (in secs): 7
Number of service centre: 2
```

**Sample Output:**

<img width="562" height="275" alt="image" src="https://github.com/user-attachments/assets/198d45a1-fb07-4735-9d99-432f29b3139f" />


## RESULT

Thus, the average number of materials in the system and conveyor, and the waiting time of each material in the system and conveyor are found successfully..
