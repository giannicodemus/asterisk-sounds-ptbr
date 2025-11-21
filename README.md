🇧🇷 Asterisk Sounds PT_BR

Olá a todos! 👋

Recentemente percebi que o asterisksounds.org não estava mais disponibilizando os pacotes de áudio para download (pode ser algo temporário ou permanente).
Como eu tinha os arquivos localmente, decidi compartilhar aqui tanto o core quanto o extra em português do Brasil, para que você possa utilizá-los facilmente.

📥 Como instalar

Abaixo segue um passo a passo simples para adicionar os sons ao seu Asterisk.

1️⃣ Acesse o diretório padrão de áudios do Asterisk:
```
cd /var/lib/asterisk/sounds
```

2️⃣ Faça o clone deste repositório:
```
git clone https://github.com/giannicodemus/asterisk-sounds-ptbr.git
```

3️⃣ Entre na pasta do repositório:
```
cd asterisk-sounds-ptbr
```

4️⃣ Mova o diretório pt_BR para dentro do diretório de sons:
```
mv pt_BR ../
```


Pronto! 🎉
Os áudios já estarão disponíveis para uso imediato no seu Asterisk.

🛠️ (Opcional) Ajustando o idioma padrão do Asterisk

Se quiser que seu Asterisk utilize o pt_BR como idioma padrão, edite o arquivo:
```
/etc/asterisk/asterisk.conf
```

E configure os parâmetros:

```
defaultlanguage = pt_BR            ; Idioma padrão
documentation_language = pt_BR     ; Idioma da documentação
```


✨ Agradecimento

Espero ter ajudado!

Se este repositório te ajudou, eu te convido a conhecer a Escola do VoIP e a mim, Gian Nicodemus:

https://www.escoladovoip.com.br

https://www.instagram.com/escoladovoip/

https://instagram.com/gian.nicodemus

https://www.youtube.com/c/GianNicodemus

https://evence.com.br/

https://evencetecnologia.com.br/


Muito obrigado!
