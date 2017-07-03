1. Baixe o repositório

  `git clone -b funciona https://github.com/pedosb/yowsup`

2. Acesse a pasta baixada

`cd yowsup`

3. Instale o yowsup

`python setup.py install`

4. Peça a autenticação (verifique que o número tem o 55, o DDD e o 9 na frente

`./yowsup-cli registration -C 55 -p 5591980323388 -r sms`

5. Quando chegar o SMS, troque o código pela senha 

`./yowsup-cli registration -C 55 -p 5591980323388 -R 923-242`

6. Se tudo ocorrer bem vai ser mostrado na tela um JSON que tem uma chave `login` e uma `pw`, como abaixo

```
status: b'ok'
login: b'559180323388'
pw: b'MrLUrd2M7ww8Vf8+AjtWDTpMUjY='
type: b'existing'
expiration: 4444444444.0
kind: b'free'
price: b'US$0.99'
cost: b'0.99'
currency: b'USD'
price_expiration: 1501872498
```

7. Copie o `login` e o `pw`, ficando `login:pw`, para o exemplo acima ficaria `559180323388:MrLUrd2M7ww8Vf8+AjtWDTpMUjY=` note que o `b` no pw não deve ser copiado e que o login é o número do telefone, porém sem o 9, assim é melhor copiar pra garantir

8. Agora é só enviar o SMS com o comando abaixo, o parâmetro para o `-s` é o número do telefone de destino, com o 55, DDD e sem o 9

`./yowsup-cli demos -l '559180323388:MrLUrd2M7ww8Vf8+AjtWDTpMUjY=' -s 559191407145 kkkksfqwasdfasdfer --debug -E s40`