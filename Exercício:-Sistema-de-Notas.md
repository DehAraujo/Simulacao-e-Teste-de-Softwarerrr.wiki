def validar_nota(nota):
    if nota >= 0 and nota <= 10:
        return True
    else:
        return False
    
def calcular_media(notas): 
    if not notas: 
        raise ValueError("Não há notas para calcular a média")
    else:
        soma = 0
        for nota in notas: 
            if validar_nota(nota) == True: 
                soma = soma + nota

        media = soma / len(notas)
    
print(validar_nota(-5));

notas = [3,5,6,8,9]
print(calcular_media(notas));

        

