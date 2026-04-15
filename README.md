# exercicio-python
Exercício python
#Desafio
tempo=0
massa= float (input('Digite o valor da massa do seu material radioativo, em g: '))

while massa >= 0.5  :
  massa= massa / 2
  tempo = tempo + 50

print('O tempo necessário para que o seu material radioativo tenha 0,5g é de ' , tempo , 'segundos')

#programa IMC
print('Seja bem-vindo ao programa')
nome=input('Digite seu nome: ')
idade=int(input('Digite sua idade, em anos: '))
peso=float(input('Digite seu peso, em KG: '))
altura=float(input('Digite sua altura, em metros: '))
genero=int(input('Qual seu genero? 1- Feminino; 2- masculino'))
imc=peso / (altura ** 2)
print('O seu índice de massa corporal é de: ' , imc )
if imc < 16:
  print('O seu índice de massa corporal indica magreza')
elif imc >= 16 and imc <= 17:
  print('O seu índice de massa corporal indica magreza moderada')
elif imc >= 17.5 and imc <= 18.5:

  print('O seu índice de massa corporal indica magreza leve ')
elif imc >= 18.5 and imc <= 25:
  print('O seu índice de massa corporal indica que você está saúdavel')
elif imc >= 25 and imc <=30:
  print('O seu índice de massa corporal indica sobrepeso')
elif imc >= 30 and imc <= 35:
  print('O seu índice de massa corporal indica obesidade I')
elif imc >= 35 and imc <= 40:
  print('O seu índice de massacorporal indica obesidade II')
else:
   print('O seu índice de massa corporal indica obesidade III')


#Programa quantidade de água
qtd_agua=peso * 35
print('A sua meta diária de água é de ' , qtd_agua , 'ml')

