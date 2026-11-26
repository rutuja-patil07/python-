class Grandparent:
    def house(self):
        print("House")
    


class parent(Grandparent):
    def car(self):
        print("car")


class child(parent):
    def bike(self):
     print("bike")


c = child()

c.house()
c.car()
c.bike()
  
