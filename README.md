def open():
    print("I'm raising money for sports tournaments.")
    print("It is important to increase kids' interest in sports.")
    print("If we can raise over $250, we will have two teams provided with jerseys")
    print("If we can raise over $300, we will have accessories to provides to the teams.")
    print("If we can raise over $400, we will have coaches provides to train the teams.")
    print("If we can raise over $450, we will rent a soccer filed for a day.")
    return()


open()

name=[0,1,2,3]
amt=[0,1,2,3]
x=0
while x < 4:
    name[x] = input("What is your full name:  ")
    amt[x] = int(input("How much would you like to give: "))
    x = x+1
    x= min(amt)
    y=max(amt)
    print(x,y)
    
total_amt = amt[0] + amt[1] + amt[2] + amt[3]


name1 = name[0].split()
print('Thank you ', name1[0] , ' for your donation of ', amt[0])

name2 = name[1].split()
print('Thank you ', name2[0] , ' for your donation of ', amt[1])

name3 = name[2].split()
print('Thank you ', name3[0] , ' for your donation of ', amt[2])

name4 = name[3].split()
print('Thank you ', name4[0] , ' for your donation of ', amt[3])

print ("we raised:", total_amt)

if total_amt >= 450:
    print("excellent soccer filed for a day")
elif total_amt >= 400:
    print("awesome provided team coaching for a day")
elif total_amt >= 300:
    print("great Provided accessories for the team")
elif total_amt >= 250:
    print("good provided teams jerseys")
else:
    print("Thank you for donations keep it up")



 

 
