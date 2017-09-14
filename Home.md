= Testador de Aliquotas =
O Testador de Aliquotas é um script utilizado na verificação de diferenças entre a Tela de Aliquotagem e o documento de especificação de aliquotas.

== Forma de uso ==
Iniciamos com o preenchimento dos campos obrigatórios da planilha Testador de Aliquotas, sendo eles: Centro, Tubo, CQ, Exame e Aliquota, conforme informações do documento de especificações.

[[imagens/campos-obrigatorios-testador-de-aliquotas.png]]


=== Regras para o preenchimento dos campos ===
<b>Centro</b> - Preenchido com o Acrônimo do Estado maiúsculo.
<br/>
<b>Tubo</b> - Preenchido com o Tipo/Momento do Tubo.
<br/>
<b>CQ</b> - Deve ser peenchido com alguns dos CQ's disponiveis, entre eles "CQ 1", "CQ 2", "CQ 3", "CQ 4" ou com o CQ padrão que pode ser representado com o campo em branco, ou com "CQ" (sem as aspas).
<br/>
<b>Exame</b> - Caso seja uma aliquota de exame o campo deve ser preenchido, preferencialmente com o caractere "x", caso o campo esteja em branco a aliquota será identificada como aliquota de armazenamento.
<br/>
<b>Aliquota</b> - Este campo deve conter o label da aliquota, da mesma forma que deverá ser exibida na tela de Aliquotagem.
<br/>
<b>Obs</b> - Campo opcional, não é utilizado nas verificações, mas pode ser utilizado para auxiliar no preenchimento dos demais campos.



== Iniciando os testes ==
No sistema Otus, selecionamos o participante do Centro e do CQ ao qual desejamos realizar o teste, após entramos na tela de aliquotagem e selecionamos o Tubo/Momento desejado.
[[imagens/tela-de-aliquotagem.png]]
<br/>

Na tela de Aliquotagem abriremos o console do navegador, utilizando o atalho (Ctrl + Shift + J), ou, a tecla F12, aproveitamos para limpar o console conforme a imagem abaixo.
[[imagens/limpar-console-tela-de-aliquotagem.png]]
<br/>

Em seguida, copiaremos o conteúdo do sctipt aliquot-tester.
[[imagens/copiar-script-aliquot-tester.png]]
<br/>

Colaremos o conteúdo no console do navegador e pressionaremos a tecla Enter para executar o script (Este procedimento só deve ser realizado uma vez para cada abertura do sistema Otus).
[[imagens/colar-script-console-tela-de-aliquotagem.png]]
<br/>

== Executando o Teste ==
Retornaremos a planilha do Testador de Aliquotas, onde precisamos preencher os filtros para validação, sendo eles: Centro, Tubo e QC, conforme imagem abaixo.
[[imagens/filtros-para-validacao-testador-de-aliquotas.png]]
<br/>

Após isso, copiaremos o conteúdo do campo "Copiar" da planilha.
[[imagens/copiar-campo-testador-de-aliquotas.png]]
<br/>

Novamente iremos até o console do navegador e colaremos o conteúdo do campo, em seguida pressionamos a tecla Enter para executar o Script
[[imagens/campo-copiar-testador-de-aliquotas.png]]
<br/>

Em seguida receberá o retorno das validações no console do navegador, caso os campos na tela não existam, ou estejam com sua ordenação alterada, a cor dos campos serão alteradas na tela, conforme imagem abaixo.
[[imagens/retorno-validacao-console-tela-de-aliquotagem.png]]
