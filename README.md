# Algorithm for QR Decomposition
## Aim:
To implement QR decomposition algorithm using the Gram-Schmidt method.
## Equipment’s required:
1.	Hardware – PCs
2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
1.	Intialize the matrix Q and u
2.	The vector u and e is given by
<img width="331" height="121" alt="Screenshot 2025-10-23 102633" src="https://github.com/user-attachments/assets/0002c382-c059-4128-9fb8-11c4d227af45" />
<img width="106" height="62" alt="Screenshot 2025-10-23 102641" src="https://github.com/user-attachments/assets/9a831045-26d3-4ed5-b917-21303cf552cd" />
<img width="116" height="72" alt="Screenshot 2025-10-23 102650" src="https://github.com/user-attachments/assets/0c756a4f-b367-4f01-857b-105ac576e494" />


3.	Obtain the Q matrix   
    <img width="227" height="47" alt="Screenshot 2025-10-23 102655" src="https://github.com/user-attachments/assets/b2ff4196-f7c4-4b9a-8340-8e0836d666e0" />

4.	Construct the upper triangular matrix R
    <img width="285" height="97" alt="Screenshot 2025-10-23 102702" src="https://github.com/user-attachments/assets/0d9d6ed6-e85c-44c3-b032-24dad85aba78" />




## Program:
```
''' 
Program to QR decomposition using the Gram-Schmidt method
Developed by BARANI
RegisterNumber: 212224230032
'''
import numpy as np
def QR_Decomposition(A):
    n,m=A.shape
    Q=np.empty((n,n))
    u=np.empty((n,n))
    u[:,0]=A[:,0]
    Q[:,0]=u[:,0]/np.linalg.norm(u[:,0])
    for i in range(1,n):
        u[:,i]=A[:,i]
        for j in range(i):
            u[:,i]-=(A[:,i]@Q[:,j])*Q[:,j]
        Q[:,i]=u[:,i]/np.linalg.norm(u[:,i])
    R=np.zeros((n,m))        
    for i in range(n):
        for j in range(i,m):
            R[i,j]=A[:,j]@Q[:,i]
    print("The Q Matrix is \n",Q)        
    print("The R Matrix is \n",R)
a=np.array(eval(input()))    
QR_Decomposition(a)
```

### Gram-Schmidt Method



<img width="1189" height="592" alt="Screenshot 2025-10-23 103303" src="https://github.com/user-attachments/assets/38d11615-ba52-47a1-8673-f5b8ed57089d" />







## Output

<img width="1225" height="587" alt="Screenshot 2025-10-23 103312" src="https://github.com/user-attachments/assets/66c713c9-26f3-4a49-a0ba-8f556817298a" />





## Result
Thus the QR decomposition algorithm using the Gram-Schmidt process is written and verified the result.
