# VideoJuego Viteh
Welcome to the VideoGames wiki!

```python
import login
import juego

opc=""
def menu(op):
    print ("\n"*50)
    if op=="1":
        us,pas=login.ingreso()
        exist,us,pas,ide=login.loguea(us,pas) ##Login
        print("entra?", exist,us,pas,ide)
        exist=True
        if  exist:
            juego.JUEGO(us,ide)
            print("Existe?")
        else:
            print ("*"*19)
            print ("Login Inorrecto")
            print ("*"*19)
    elif  op=="2":
        us,con=login.ingreso()
        if login.existe(us,con):         ##Registro
            print ("*"*26)
            print ("El Usuario Ya Existe")
            print ("*"*26)
        else:
            login.graba(us,con)
            print ("Se Ha Registrado el Usuario: {0}".format(us))
    elif op=="3":
        print ("Programa Finalizado...")
################MAIN###############################
while opc != "3":
    print( "Login: 1")
    print ("Registro: 2")
    print ("Salir: 3")
    opc=input("->")
    menu(opc)
```
