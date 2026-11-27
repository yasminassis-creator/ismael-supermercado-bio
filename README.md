# Link da bio do Ismael Supermercado

Página de links do Instagram do Ismael Supermercado (Campos Altos, MG), no endereço bio.ismaelsupermercado.com.br.

Ela foi refeita em 27/11/2026 a partir da página que estava no Lovable, com os mesmos textos, cores, logo e links. O endereço do botão "Como chegar" perdeu o travessão, e as animações ganharam um brilho que passa sozinho pelos botões no celular, o logo flutuando e o fundo se mexendo devagar. Quem deixa o celular com "reduzir movimento" ligado vê a página parada.

## O que tem aqui

- `index.html`: a página inteira (texto, cores e links ficam todos nesse arquivo).
- `logo.png`: o logo, que também aparece como ícone da aba.
- `CNAME`: diz ao GitHub Pages que a página atende em bio.ismaelsupermercado.com.br.

## Como trocar um link ou um texto

Abra o `index.html`, procure o botão pelo título (por exemplo "Fale conosco") e troque o endereço que está em `href="..."` ou o texto entre as tags. Depois é só salvar, fazer o commit e mandar para o GitHub, e em um ou dois minutos a página atualiza.

## Domínio e hospedagem

O domínio (ismaelsupermercado.com.br) e a hospedagem são duas coisas diferentes.

O domínio é registrado no registro.br e tem que ser renovado todo ano. Ele vence em 20/07/2027 e o boleto sai pelo painel do registro.br. Se passar muito tempo vencido, o domínio fica livre para outra pessoa registrar.

A hospedagem é onde a página fica guardada. Antes era no Lovable, pago pelo gestor anterior, e agora é no GitHub Pages, que é de graça para repositório público.

## Ligar o domínio ao GitHub Pages

1. No GitHub, em Settings, Pages: Source "Deploy from a branch", branch `main`, pasta `/ (root)`. O campo Custom domain já vem preenchido pelo arquivo `CNAME`.
2. No registro.br, no domínio ismaelsupermercado.com.br, em DNS, Editar zona: apagar o registro `bio` do tipo A (que aponta para 185.158.133.1, o Lovable) e criar um registro `bio` do tipo CNAME apontando para `yasminassis-creator.github.io.`
3. Esperar o DNS atualizar (pode levar algumas horas) e marcar "Enforce HTTPS" no GitHub Pages quando a opção liberar.
