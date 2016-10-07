# jquery-assinadorDigitalDiscus
![logo Discus Tecnologia](http://www.discustecnologia.com.br/images/logo_pq.png)
##### Plugin jQuery Assinador Digital - Discus Tecnologia

---
# 
# 

Plugin jQuery para comunicação com o Assinador Digital - Discus Tecnologia Este plugin para jQuery é distribuído livremente, mas o uso do Assinador Digital requer licença, entre em contato para adiquirir sua licença pelo email contato@discustecnologia.com.br, ou se preferir veja mais informações em [www.discustecnologia.com.br](www.discustecnologia.com.br).

> **Autor**: Rodrigo Ramos rodrigoramos@discustecnologia.com.br

> **Licença**: The MIT License (MIT) Copyright (c) 2016 Discus Tecnologia. Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions: The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software. THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
# 
# 

---
## Métodos
# 
# 

#### signPDF(authkey, obj) → {callback}
Envia arquivos no formato PDF para o assinador assinar. Os arquivos devem ser exclusivamente no formato PDF.
##### Parâmetros

| Nome | Tipo | Descrição |
|---|---|---|
| authkey |	string | Chave de autorização para assinatura no formato JWT (JSON Web Token) gerada no servidor da Discus Tecnologia. |
| obj |	Object | Objeto contendo as funções de callback success e error. |

##### Retorno:
Tipo: callback

Retorna arquivo .pdf assiando em caso de sucesso ou em caso de erro ou retorna um objeto JSON no seguinte formato: { "success": {Boolean}, "msg":{string} } ou uma mensagem em texto simples.

##### Exemplo
```js
$('#file').signPDF('f348gf73gf3gfy73gg43g.f43f34gf34g43g34g45g34.g45g542g524g35342gt24g42', {
		success: function(blob){
			saveAs(blob, "teste.pdf");
		},
		error: function(statusCode, msg){
			console.log(statusCode == 0 ? msg: JSON.parse(msg));
		}
});
```




#### verifyData(authkey, obj, showValidator) → {callback}
Envia arquivo .p7s para validação da(s) assinatura(s) ao assinador
##### Parâmetros

| Nome | Tipo | Descrição |
|---|---|---|
| authkey |	string | Chave de autorização para assinatura no formato JWT (JSON Web Token) gerada no servidor da Discus Tecnologia. |
| obj |	Object | Objeto contendo as funções de callback success e error. |
| showValidator | Boolean | Se true exibe a aplicação de validação de assinaturas do assinador, se false retorna os dados da validação em formato JSON. |

##### Retorno:
Tipo: callback

Retorna arquivo um objeto JSON informando que a validação está em andamento caso seja exibida a aplicação de validação do assinador, um objeto JSON contendo informações sobre a(s) assinatura(s).

##### Exemplo
```js
$('#file').verifyData('f348gf73gf3gfy73gg43g.f43f34gf34g43g34g45g34.g45g542g524g35342gt24g42', {
		success: function(blob){
			console.log(blob);
		},
		error: function(statusCode, msg){
			console.log(statusCode == 0 ? msg: JSON.parse(msg));
		}
}, false);
```





#### verifyPDF(authkey, obj, showValidator) → {callback}
Envia arquivo PDF para validação da(s) assinatura(s) ao assinador
##### Parâmetros

| Nome | Tipo | Descrição |
|---|---|---|
| authkey |	string | Chave de autorização para assinatura no formato JWT (JSON Web Token) gerada no servidor da Discus Tecnologia. |
| obj |	Object | Objeto contendo as funções de callback success e error. |
| showValidator | Boolean | Se true exibe a aplicação de validação de assinaturas do assinador, se false retorna os dados da validação em formato JSON. |

##### Retorno:
Tipo: callback

Retorna arquivo um objeto JSON informando que a validação está em andamento caso seja exibida a aplicação de validação do assinador, um objeto JSON contendo informações sobre a(s) assinatura(s).

##### Exemplo
```js
$('#file').verifyPDF('f348gf73gf3gfy73gg43g.f43f34gf34g43g34g45g34.g45g542g524g35342gt24g42', {
		success: function(blob){
			console.log(blob);
		},
		error: function(statusCode, msg){
			console.log(statusCode == 0 ? msg: JSON.parse(msg));
		}
}, false);
```





#### signData(data, authkey, obj) → {callback}
Enviar dados em formato texto para o assinador.
##### Parâmetros

| Nome | Tipo | Descrição |
|---|---|---|
| data | string | Dados a serem assinados. |
| authkey |	string | Chave de autorização para assinatura no formato JWT (JSON Web Token) gerada no servidor da Discus Tecnologia. |
| obj |	Object | Objeto contendo as funções de callback success e error. |


##### Retorno:
Tipo: callback

Retorna arquivo .p7s em caso de sucesso ou
	 * em caso de erro ou retorna um objeto JSON no seguinte formato: { "success": {Boolean}, "msg":{string} } ou uma mensagem em texto simples.

##### Exemplo
```js
$.signData(JSON.stringify({"teste":123}), 'f348gf73gf3gfy73gg43g.f43f34gf34g43g34g45g34.g45g542g524g35342gt24g42', {
		success: function(blob){
			saveAs(blob, "signed.p7s");
		},
		error: function(statusCode, msg){
			console.log(statusCode == 0 ? msg: JSON.parse(msg));
		}
});
```






#### signerIsActive(callback) → {callback}
Checar se o assinador está online.
##### Parâmetros

| Nome | Tipo | Descrição |
|---|---|---|
| callback | function | Função de callback que recebe true se o assinador está ativo ou false caso contrário. |


##### Retorno:
Tipo: Boolean

Retorna true se o assinador está ativo ou false caso contrário.

##### Exemplo
```js
$.signerIsActive(function(active){
	console.log(active);
});
```








#### signerIsActiveSync(Boolean) → {Boolean}
Checar se o assinador está online de forma síncrona.
> **Deprecated**

##### Retorno:
Tipo: Boolean

Retorna true se o assinador está online, false senão.

##### Exemplo
```js
//deprecated
console.log($.signerIsActiveSync());
```