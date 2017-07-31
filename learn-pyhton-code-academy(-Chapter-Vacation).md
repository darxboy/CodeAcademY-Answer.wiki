Welcome to the CodeAcademY-Answer wiki!
learn pyhton code academy

# Set maximum to the max value of any set of numbers on line 3!

maximum = max(7,8,9)

print maximum



# Set minimum to the min value of any set of numbers on line 3!

minimum = min (10,90, 100)

print minimum

# something learn about value
absolute = abs(-42)

print absolute



# belajar fungsi

def shut_down (s):
    if s.upper() == "YES":
        return "Shutting down"
    elif s.upper() == "NO":
        return "Shutdown aborted"
    else:
        return "Sorry"



# review module


import math
print math.sqrt(13689)




#review function

def distance_from_zero(jauh):
    if  type(jauh) == int:
        return abs (jauh)
    elif type(jauh) == float:
        return abs (jauh)
    else:
        return "Nope"



TAKING VACATION

def answer():
    return 42


PLANNING YOUR TRIP

def hotel_cost(nights):
    return 140 * nights




##Getting There ##

def hotel_cost(nights):
    return 140 * nights

def plane_ride_cost (city):
    if city =="Charlotte":
       return 183
    elif city =="Tampa":
        return 220
    elif city =="Pittsburgh":
        return 222
    elif city =="Los Angeles":
        return 475



##Transportation ##

def hotel_cost(nights):
    return 140 * nights

def plane_ride_cost(city):
    if city =="Charlotte":
        return 183
    elif city =="Tampa":
        return 220
    elif city =="Pittsburgh":
        return 222
    elif city =="Los Angeles":
        return 475

def rental_car_cost(days):
    if days < 3:
        return 40 * days
    elif days >= 7:
         return 40 * days -50
    else:
        return 40 * days - 20



## Pull it Together ##

def hotel_cost(nights):
    return 140 * nights

def plane_ride_cost(city):
    if city =="Charlotte":
        return 183
    elif city =="Tampa":
        return 220
    elif city =="Pittsburgh":
        return 222
    elif city =="Los Angeles":
        return 475

def rental_car_cost(days):
    if days < 3:
        return 40 * days
    elif days >= 7:
         return 40 * days -50
    else:
        return 40 * days - 20
        

def trip_cost(city, days):
    return rental_car_cost(days)+plane_ride_cost(city)+hotel_cost(days)



## Hey You Never Know!

def hotel_cost(nights):
    return 140 * nights

def plane_ride_cost(city):
    if city =="Charlotte":
        return 183
    elif city =="Tampa":
        return 220
    elif city =="Pittsburgh":
        return 222
    elif city =="Los Angeles":
        return 475

def rental_car_cost(days):
    if days < 3:
        return 40 * days
    elif days >= 7:
         return 40 * days -50
    else:
        return 40 * days - 20
        

def trip_cost(city, days, spending_money):
    return rental_car_cost(days)+plane_ride_cost(city)+hotel_cost(days)+spending_money
    
    
    
#### 
Plan Your Trip!
###



def hotel_cost(nights):
    return 140 * nights

def plane_ride_cost(city):
    if city =="Charlotte":
        return 183
    elif city =="Tampa":
        return 220
    elif city =="Pittsburgh":
        return 222
    elif city =="Los Angeles":
        return 475

def rental_car_cost(days):
    if days < 3:
        return 40 * days
    elif days >= 7:
         return 40 * days -50
    else:
        return 40 * days - 20
        

def trip_cost(city, days, spending_money):
    return rental_car_cost(days)+plane_ride_cost(city)+hotel_cost(days)+spending_money
print trip_cost("Los Angeles", 5, 600)
    




    
    