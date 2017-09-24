"""
Created on Sun Sep 24 15:45:45 2017

@author: dustinscarter
"""
#Check input and out


# Try to add something here to remind the user not to assign ridiculus numbers!
R = 1.097e-2
i=0
t=3
good_m = False
good_n = False
while good_m is False:
    m=int(input("type a positive integer value for m: "))
    if m <= 0:
        i=i+1
        print("m must be positive integer, please enter another number:")
        if i==t:
            print("sorry get your act together")
            good_n = True
            break
    else:
        good_m = True      
        

            
            
   


while good_n is False:        
    n=int(input("type positive integer value greater than m for n: "))
    if n<=m:
        i=i+1
        print("n must be greater than ", m, ",  please enter another number:")
        if i==t:
            print("sorry get your act together")
            break
        
    else:
        good_n = True
        invlambda = R*(1.0/m**2 - 1/n**2)
        print("m=",m, ", n=",n, ', wavelength is', 1/invlambda, "nm")

