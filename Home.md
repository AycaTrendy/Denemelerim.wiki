Welcome to the Denemelerim wiki!
import random

values={'Two':2,'Three':3,'Four':4,'Five':5,'Six':6,'Seven':7,'Eight':8,'Nine':9,'Ten':10,'Jack':11,'Queen':12,'king':13,'Ace':14}

suits = ('Hearts','Diamonds','Clubs','Spades')
ranks = ('Two','Three','Four','Five','Six','Seven','Eight','Nine','Ten','Jack','Queen','king','Ace')

class cards:
    
    def __init__(self,suit,rank):
        self.suit = suit 
        self.rank=rank
        
    def __str__(self):
        return 'Card = ' + self.suit + ' - ' +  self.rank 
    

class Deck:
    
    cdeck=[]

    def __init__(self):
        
        self.cdeck = []

        for i in suits:
            for j in ranks:
                kard = cards(i,j)
                self.cdeck.append(kard)

    def __str__(self):
            for card_object in self.cdeck:
                print(card_object)
            return ''
    
                
    def suff(self):
        random.shuffle(self.cdeck)

    def cikar(self):
        return self.cdeck.pop(0)
        
        
class Player:
    
    def __init__(self,name):
        self.name = name
        self.all_cards=[]
        
    
    def ekle(self,card):
        
        if type(card)==type([]):
            self.all_cards.extend(card)
        else:
            self.all_cards.append(card)

    def cikar(self):
        return self.all_cards.pop(0)
                  
    def __str__(self):
            for card_object in self.all_cards:
                print(card_object)
            return ''