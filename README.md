# Fundamentos da Programação Web 🌐

### HTML: A Estrutura da Web 
HTML significa *HyperText Markup Language (Linguagem de Marcação de Hipertexto)*. Ele é a base de toda página web, responsável por estruturar o conteúdo.

### HyperText
O conceito de "Hipertexto" é o que torna a web tão interconectada.

- Textos Puros: Assim como em livros ou revistas, o HTML lida com conteúdo textual.
- Links: A grande sacada do hipertexto são os links. Eles permitem navegar entre diferentes documentos (páginas web), transformando a web em uma rede de informações interligadas.

Exemplo: Um clique em uma palavra azul te leva para outra página.
- Mídia: Além de texto e links, o HTML também permite incorporar outros tipos de mídia, como imagens, vídeos e áudios, tornando o conteúdo mais rico.
---------------
### Markup
"Markup" significa marcação. No HTML, usamos tags para marcar e descrever cada parte do conteúdo.

- Tags: São as "etiquetas" que definem o tipo de conteúdo. Elas geralmente vêm em pares, com uma tag de abertura e uma de fechamento, e o conteúdo fica entre elas.

Exemplo: ```<p>Este é um parágrafo.</p> (A tag <p> marca um parágrafo).```

Exemplo de Link: ```<a href="https://rocketseat.com.br">Acessar Rocketseat</a> (A tag <a> cria um link).```

- Atributos: Fornecem informações adicionais sobre as tags. Eles são adicionados dentro da tag de abertura.

Exemplo: No link acima, ```href="https://rocketseat.com.br"``` é um atributo que especifica o endereço (URL) para onde o link aponta.

- Atributos Globais: São atributos que podem ser usados em qualquer tag HTML, adicionando funcionalidades comuns.

Exemplos:

```
id="meuId": Usado para identificar um elemento de forma única na página.

class="minha-classe": Usado para agrupar elementos com características semelhantes para estilização ou manipulação via JavaScript.
```
---------------
### Language
"Language" se refere à linguagem em si.

Sintaxe: É o conjunto de regras que define a "maneira correta de escrever" o código HTML para que o navegador entenda o que você quer fazer.


# HTTP: A Comunicação na Web 💬
HTTP significa *HyperText Transfer Protocol (Protocolo de Transferência de Hipertexto)*. Ele é o conjunto de regras que permite que seu navegador (cliente) se comunique com um servidor web para enviar e receber informações (como páginas HTML, imagens, etc.).

### Entendendo o Significado
- HyperText: Indica que o protocolo é feito para transferir informações que podem conter links e outros tipos de mídia, não apenas texto puro.
- Transfer: Refere-se à ação de transferência de dados (enviar e receber) entre o cliente (seu navegador) e o servidor.
- Protocol: É um conjunto de regras bem definidas que os computadores seguem para se comunicar. Sem um protocolo, eles não se entenderiam.

### Métodos HTTP (Verbos)
São as "ações" que você pode pedir para um servidor fazer com um recurso.
```
GET: Solicita dados de um servidor (ex: carregar uma página web, uma imagem). É como "Me dê isso".

POST: Envia dados para um servidor para criar um novo recurso (ex: enviar um formulário de cadastro). É como "Crie isso com estes dados".

PUT/PATCH: Envia dados para um servidor para atualizar um recurso existente.

PUT: Geralmente substitui o recurso inteiro. É como "Substitua tudo isso por isto aqui".

PATCH: Geralmente atualiza apenas uma parte do recurso. É como "Altere só esta parte aqui".

DELETE: Solicita a remoção de um recurso do servidor. É como "Apague isso".
```

### Headers (Cabeçalhos)
São informações extras, metadados, que são enviados junto com a solicitação ou a resposta HTTP. Eles fornecem contexto sobre a comunicação.

Exemplo: O cabeçalho Content-Type informa ao navegador que tipo de dado está sendo enviado (ex: ```text/html para uma página web, application/json para dados```).


# URL: O Endereço na Web  ⬅️
URL significa *Uniform Resource Locator (Localizador Uniforme de Recurso)*. É basicamente o endereço de algo na internet.

As URLs são construídas para encontrar um recurso específico na web. Um recurso pode ser quase qualquer coisa: uma página HTML, uma imagem (.png, .jpg), um vídeo (.mp4), um arquivo PDF, um arquivo CSS, um arquivo JavaScript, etc.

Toda URL precisa de um endereço completo para que o navegador saiba exatamente onde encontrar aquele recurso específico.

Exemplo: ```https://www.youtube.com/watch?v=dQw4w9WgXcQ``` é uma URL completa para um vídeo no YouTube.


# IP e DNS: Encontrando Servidores 💻

### IP 
IP significa *Internet Protocol*.

É o endereço numérico único de cada computador (servidor, celular, etc.) conectado à internet. Pense nele como o número da casa de cada máquina na "rua" da internet.

Exemplo: ```192.168.1.1 ou 203.0.113.45 (são apenas exemplos).```

### DNS
DNS significa *Domain Name System (Sistema de Nomes de Domínio)*.

É como a lista telefônica da internet. Ele traduz os nomes de domínio (que são fáceis para os humanos lembrarem) para os endereços IP numéricos (que os computadores usam).

Exemplo: Quando você digita ```rocketseat.com.br (um domínio)``` no seu navegador, o DNS traduz esse nome para o endereço IP do servidor da Rocketseat (ex: ```123.32.1.12```), permitindo que seu navegador se conecte a ele.