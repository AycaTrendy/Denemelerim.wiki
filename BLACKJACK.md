import random

values={'Two':2,'Three':3,'Four':4,'Five':5,'Six':6,'Seven':7,'Eight':8,'Nine':9,'Ten':10,'Jack':11,'Queen':12,'king':13,'Ace':1}

suits = ('Hearts','Diamonds','Clubs','Spades')
ranks = ('Two','Three','Four','Five','Six','Seven','Eight','Nine','Ten','Jack','Queen','king','Ace')

class cards:
    
    def __init__(self,suit,rank):
        self.suit = suit 
        self.rank=rank
        
    def __str__(self):
        return 'Card = ' + self.suit + ' - ' +  self.rank 
    
    
class deck:
    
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
            

    def shuffle(self):
        random.shuffle(self.cdeck)
        
    def card_cek(self):
        return self.cdeck.pop(0)
        
class player:
    
    def __init__(self,name,acc):
        self.name = name 
        self.acc = acc
        self.deck=[]
        self.toplam1 = 0
        self.toplam2= 0 
        
    def add_card(self,card):
        self.deck.append(card)

    def add_account(self,meblag):
        self.acc+= meblag
        
    def rem_account(self,meblag):
        self.acc= self.acc-meblag

    def add_card(self,card):
        self.deck.append(card)

        
    def __str__(self):
        for i in self.deck:
            print(i)
        return 'Name :'+ self.name

def toplam(player1):
    alt1 = 0 
    alt2 = 0
    
    for i in player1.deck:
        if i.rank == 'Ace':
            alt1 += 13
            alt2 += 1
        else:
            alt1 += values[i.rank]
            alt2 += values[i.rank]
                
    print(f"Toplam = {alt1}  - {alt2} ")
    player1.toplam1= alt1 
    player1.toplam2= alt2
    
    if alt1 > 21 and alt2 > 21 :
        return False 
    else:
        return True

        
inp=input("Lütfen adınızı giriniz ")
acc=input("Lütfen hesap miktarınızı giriniz ")
player_1=player(inp,int(acc))
player_2=player('COMP',1000)
devam=True
while devam:

    deck_liste=deck()
    deck_liste.shuffle()
    
    player_devam=True 
    player_1_busted = False 
    comp_busted = False 
    comp_devam=True 
    
    bet=int(input("Oyunu açıyorum ne kadar bet ediyorsun ?  "))
    
    while player_devam:
            
            my_card=deck_liste.card_cek()
            print(my_card)
            player_1.add_card(my_card)

            '''for i in player_1.deck:
                print(i)
            '''
            
            player_devam = toplam(player_1)
            
            if player_devam and not ( player_1.toplam1 == 21 or  player_1.toplam2 == 21):
            
                inp=input(player_1.name+" kart çekmek  istiyor musunuz ? E/H ")  
        
                if inp == 'H':
                    player_devam= False 
            else:
                
                print(player_1.name+ " maalesef busted ")
                player_1_busted= True
                comp_devam=False 
    

    while comp_devam:
        my_card=deck_liste.card_cek()
        player_2.add_card(my_card)
        
        for i in player_2.deck:
                print(i)
                
        comp_devam = toplam(player_2)
        
        if comp_devam:
            if player_2.toplam1 > player_1.toplam1:
                comp_devam = False 
        else:
            print("Computer Busted")
            comp_busted= True 
        
    if  player_1_busted:
        print(" Comp kazandi")
        player_1.rem_account(bet)
    elif comp_busted: 
        print(player_1.name+ "kazandi")
        player_1.add_account(bet)
    elif max(player_1.toplam1%22,player_1.toplam1%22) < max(player_2.toplam1%22,player_2.toplam1%22)  :
        print(" Comp kazandi")
        player_1.rem_account(bet)
    else:
        print(player_1.name+ "  kazandi!!!")
        player_1.add_account(bet)
    
    inp='x'
    
    
        
    while inp not in ('E','H'):
        player_1.deck=[]
        player_2.deck=[]
        print(f"Kalan para {player_1.acc}")   
        inp=input(player_1.name+" devam etmek istiyor musunuz ? E/H ")   
        if inp == 'H':
            devam= False 
            print(player_1.name+" görüşürüz")
        
    