import sys

#Menu
def menu():
    Hex=""
    print("\nConvertir numero a sistema: ")
    print("1.-Binario.")
    print("2.-Hexadecimal.")
    print("3.-Octal.")
    print("4.-Salir.")
    opcion=int(raw_input("\nInserte opcion:"))
    if opcion==1:
        num=int(raw_input("\nInserte numero entero"))
        print(str(num)+" es igual a")
        print(converNum(num,2))
        menu()
    elif opcion==2:
        num=int(raw_input("\nInserte numero entero"))
        print(str(num)+" es igual a")
        print converNum(num,16)
        menu()
    elif opcion==3:
        num=int(raw_input("\nInserte numero entero"))
        print(str(num)+" es igual a")
        print(converNum(num,8))
        menu()
    elif opcion==4:
        sys.exit()

#Funcion Conversion

def converNum (num,base):
    #Diccionario de letras para convertir a Hex
    dic={0:"0",1:"1",2:"2",3:"3",4:"4",5:"5",6:"6",7:"7",8:"8",9:"9",10:"A",11:"B",12:"C",13:"D",14:"E",15:"F"}
    conversion=0
    toHex=""
    a=1
    res=0
    if base<10:
        while num!=0:
            res=num%base
            num=num/base
            conversion=conversion+(res*a)
            a=a*10
        return conversion
    elif base>10:
        while num!=0:
            res=num%base
            num=num/base
            toHex=(dic[res])+toHex
        return toHex

menu()
