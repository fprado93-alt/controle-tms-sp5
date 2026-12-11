# Controle de TMS · Distrito SP5
Desenvolvido por Felipe Prado

Arquivos:
- index.html: o site
- config.js: dados do Firebase e o seu email de administrador
- firestore.rules: regras de segurança do banco (cole no Firebase)
- _headers: impede o site de aparecer no Google

Como funciona:
- Só quem tem login E foi liberado por você vê os dados.
- Só o seu email (adminEmail) importa planilhas, remove importações e libera funcionários.
- O funcionário cria a conta na tela de entrada; você libera o email em
  "Dados carregados e importações > Acesso dos funcionários".
