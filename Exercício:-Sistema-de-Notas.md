def validar_nota(nota):
    if nota >= 0 and nota <= 10:
        return True
    else:
        return False
    
def calcular_media(notas): 
    soma = 0
    notas_validas = []
    notas_invalidas = []
    if not notas: 
        raise ValueError("Não há notas para calcular a média")
    else:
        for nota in notas: 
            if validar_nota(nota) == True: 
                notas_validas.append(nota)
            else:
                notas_invalidas.append(nota)
                
        if len(notas_invalidas) == len(notas):
            raise ValueError("Não há notas válidas para calcular média")
        else:
            for nota in notas_validas:
                soma += nota
            print("Lista com notas válidas ", notas_validas)
            print("Soma ", soma)                        
            media = soma / len(notas_validas)
            return media
        
def obter_situacao(media):
    if media >= 7 and media <= 10:
        return "Aprovado"
    elif(media >= 5 and media < 7):
        return "Recuperacao"
    elif(media >= 0 and media < 5):
        return "Reprovado"
    else:
        raise ValueError("Média inválida")
    
def calcular_estatisticas(notas):
    media = calcular_media(notas)
    maior = max(notas)
    menor = min(notas)

    if(obter_situacao == "Aprovados"):
        aprovados += 1
    elif(obter_situacao == "Recuperacao"):
        recuperacao = +1
    elif(obter_situacao == "Reprovados"):
        reprovados = +1
    
    return dict {
        "media": media,
        "maior": maior,
        "menor": menor,
        "aprovados": aprovados,
        "recuperacao": recuperacao,
        "reprovados": reprovados
    }


    
#print(validar_nota(-5));

notas = [3,-2,6,12,9]

#print(calcular_media(notas));
#print(obter_situacao(-2))


        

