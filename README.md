# Lista-de-Exerc-cios---Estrutura-de-Decis-o-
Lista de Exercícios

# ==========================================
# EXERCÍCIO 01
# ==========================================
num1 = float(input())
num2 = float(input())
if num1 > num2:
    print(num1)
else:
    print(num2)

# ==========================================
# EXERCÍCIO 02
# ==========================================
valor = float(input())
if valor > 0:
    print("positivo")
elif valor < 0:
    print("negativo")
else:
    print("zero")

# ==========================================
# EXERCÍCIO 03
# ==========================================
letra = input().upper()
if letra == 'F':
    print("F - Feminino")
elif letra == 'M':
    print("M - Masculino")
else:
    print("Sexo Inválido")

# ==========================================
# EXERCÍCIO 04
# ==========================================
letra = input().lower()
if letra in 'aeiou':
    print("vogal")
else:
    print("consoante")

# ==========================================
# EXERCÍCIO 05
# ==========================================
n1 = float(input())
n2 = float(input())
media = (n1 + n2) / 2
if media == 10:
    print("Aprovado com Distinção")
elif media >= 7:
    print("Aprovado")
else:
    print("Reprovado")

# ==========================================
# EXERCÍCIO 06
# ==========================================
a = float(input())
b = float(input())
c = float(input())
print(max(a, b, c))

# ==========================================
# EXERCÍCIO 07
# ==========================================
a = float(input())
b = float(input())
c = float(input())
print(max(a, b, c))
print(min(a, b, c))

# ==========================================
# EXERCÍCIO 08
# ==========================================
p1 = float(input())
p2 = float(input())
p3 = float(input())
if p1 < p2 and p1 < p3:
    print("Compre o primeiro produto")
elif p2 < p1 and p2 < p3:
    print("Compre o segundo produto")
else:
    print("Compre o terceiro produto")

# ==========================================
# EXERCÍCIO 09
# ==========================================
lista = []
lista.append(float(input()))
lista.append(float(input()))
lista.append(float(input()))
lista.sort(reverse=True)
print(lista)

# ==========================================
# EXERCÍCIO 10
# ==========================================
turno = input().upper()
if turno == 'M':
    print("Bom Dia!")
elif turno == 'V':
    print("Boa Tarde!")
elif turno == 'N':
    print("Boa Noite!")
else:
    print("Valor Inválido!")

# ==========================================
# EXERCÍCIO 11
# ==========================================
salario = float(input())
if salario <= 280:
    p = 20
elif salario <= 700:
    p = 15
elif salario <= 1500:
    p = 10
else:
    p = 5
aumento = salario * (p / 100)
novo_salario = salario + aumento
print(salario, p, aumento, novo_salario)

# ==========================================
# EXERCÍCIO 12
# ==========================================
valor_hora = float(input())
horas_trabalhadas = float(input())
bruto = valor_hora * horas_trabalhadas
if bruto <= 900:
    ir_p = 0
elif bruto <= 1500:
    ir_p = 5
elif bruto <= 2500:
    ir_p = 10
else:
    ir_p = 20
ir = bruto * (ir_p / 100)
inss = bruto * 0.10
fgts = bruto * 0.11
total_descontos = ir + inss
liquido = bruto - total_descontos
print(bruto, ir, inss, fgts, total_descontos, liquido)

# ==========================================
# EXERCÍCIO 13
# ==========================================
dia = input()
dias = {"1":"Domingo", "2":"Segunda", "3":"Terça", "4":"Quarta", "5":"Quinta", "6":"Sexta", "7":"Sábado"}
print(dias.get(dia, "valor inválido"))

# ==========================================
# EXERCÍCIO 14
# ==========================================
n1 = float(input())
n2 = float(input())
m = (n1 + n2) / 2
if m >= 9: c = "A"
elif m >= 7.5: c = "B"
elif m >= 6: c = "C"
elif m >= 4: c = "D"
else: c = "E"
status = "APROVADO" if c in "ABC" else "REPROVADO"
print(n1, n2, m, c, status)

# ==========================================
# EXERCÍCIO 15
# ==========================================
l1 = float(input())
l2 = float(input())
l3 = float(input())
if (l1+l2 > l3) and (l1+l3 > l2) and (l2+l3 > l1):
    if l1 == l2 == l3: print("Equilátero")
    elif l1 == l2 or l1 == l3 or l2 == l3: print("Isósceles")
    else: print("Escaleno")
else:
    print("Não é um triângulo")

# ==========================================
# EXERCÍCIO 16
# ==========================================
a = float(input())
if a == 0:
    print("Encerrado")
else:
    b = float(input())
    c = float(input())
    delta = b**2 - 4*a*c
    if delta < 0:
        print("Sem raízes reais")
    elif delta == 0:
        print(-b / (2*a))
    else:
        r1 = (-b + delta**0.5) / (2*a)
        r2 = (-b - delta**0.5) / (2*a)
        print(r1, r2)

# ==========================================
# EXERCÍCIO 17
# ==========================================
ano = int(input())
if (ano % 4 == 0 and ano % 100 != 0) or (ano % 400 == 0):
    print("Bissexto")
else:
    print("Não é bissexto")

# ==========================================
# EXERCÍCIO 18
# ==========================================
data = input().split('/')
d, m, a = int(data[0]), int(data[1]), int(data[2])
valida = False
if m in [1,3,5,7,8,10,12] and 1 <= d <= 31: valida = True
elif m in [4,6,9,11] and 1 <= d <= 30: valida = True
elif m == 2:
    if (a%4==0 and a%100!=0) or (a%400==0):
        if 1 <= d <= 29: valida = True
    elif 1 <= d <= 28: valida = True
print("Válida" if valida else "Inválida")

# ==========================================
# EXERCÍCIO 19
# ==========================================
num = int(input())
c = num // 100
d = (num % 100) // 10
u = num % 10
saida = []
if c > 0: saida.append(f"{c} centena" + ("s" if c > 1 else ""))
if d > 0: saida.append(f"{d} dezena" + ("s" if d > 1 else ""))
if u > 0: saida.append(f"{u} unidade" + ("s" if u > 1 else ""))
print(", ".join(saida))

# ==========================================
# EXERCÍCIO 20
# ==========================================
n1 = float(input())
n2 = float(input())
n3 = float(input())
m = (n1 + n2 + n3) / 3
if m == 10: print("Aprovado com Distinção")
elif m >= 7: print(f"Aprovado - Média: {m}")
else: print(f"Reprovado - Média: {m}")

# ==========================================
# EXERCÍCIO 21
# ==========================================
valor = int(input())
if 10 <= valor <= 600:
    for nota in [100, 50, 10, 5, 1]:
        qtd = valor // nota
        valor %= nota
        if qtd > 0: print(f"{qtd} nota(s) de {nota}")

# ==========================================
# EXERCÍCIO 22
# ==========================================
num = int(input())
print("par" if num % 2 == 0 else "ímpar")

# ==========================================
# EXERCÍCIO 23
# ==========================================
num = float(input())
print("inteiro" if num == round(num) else "decimal")

# ==========================================
# EXERCÍCIO 24
# ==========================================
n1 = float(input())
n2 = float(input())
op = input()
if op == '+': res = n1 + n2
elif op == '-': res = n1 - n2
elif op == '*': res = n1 * n2
elif op == '/': res = n1 / n2
p = "par" if res % 2 == 0 else "ímpar"
s = "positivo" if res >= 0 else "negativo"
t = "inteiro" if res == round(res) else "decimal"
print(res, p, s, t)

# ==========================================
# EXERCÍCIO 25
# ==========================================
cont = 0
if input().lower() == "sim": cont += 1
if input().lower() == "sim": cont += 1
if input().lower() == "sim": cont += 1
if input().lower() == "sim": cont += 1
if input().lower() == "sim": cont += 1
if cont == 2: print("Suspeita")
elif 3 <= cont <= 4: print("Cúmplice")
elif cont == 5: print("Assassino")
else: print("Inocente")

# ==========================================
# EXERCÍCIO 26
# ==========================================
litros = float(input())
tipo = input().upper()
if tipo == 'A':
    preco = 1.90
    desc = 0.03 if litros <= 20 else 0.05
else:
    preco = 2.50
    desc = 0.04 if litros <= 20 else 0.06
total = litros * preco * (1 - desc)
print(total)

# ==========================================
# EXERCÍCIO 27
# ==========================================
morangos = float(input())
maças = float(input())
p_mor = 2.50 if morangos <= 5 else 2.20
p_mac = 1.80 if maças <= 5 else 1.50
total_pago = (morangos * p_mor) + (maças * p_mac)
if (morangos + maças > 8) or (total_pago > 25):
    total_pago *= 0.90
print(total_pago)

# ==========================================
# EXERCÍCIO 28
# ==========================================
tipo = input()
qtd = float(input())
cartao = input().lower()
precos = {"File Duplo": (4.90, 5.80), "Alcatra": (5.90, 6.80), "Picanha": (6.90, 7.80)}
p_unit = precos[tipo][0] if qtd <= 5 else precos[tipo][1]
total = qtd * p_unit
desc = total * 0.05 if cartao == "sim" else 0
print(tipo, qtd, total, desc, total-desc)
