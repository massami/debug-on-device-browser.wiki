# Passo a passo para debug via Google Chrome do Android no Desktop

1. Instalar **Android SDK Manager** (ou o **Android Studio** que já contempla o SDK Manager):
![](https://raw.githubusercontent.com/massami/debug-on-device-browser/master/1.0.png?v20200827)

2. Garanta que o **Google USB Driver** esteja instalado:
![](https://raw.githubusercontent.com/massami/debug-on-device-browser/master/2.0.png?v20200827)

3. Adicione o local do SDK Platform Tools nas **variáveis de ambiente**:
![](https://raw.githubusercontent.com/massami/debug-on-device-browser/master/3.0.png?v20200827)

4. [Habilite o modo desenvolvedor](https://developer.android.com/studio/debug/dev-options.html) em seu dispositivo Android e ligue a opção **Depuração USB**:
![](https://raw.githubusercontent.com/massami/debug-on-device-browser/master/4.0.png?v20200827)

5. Verifique se está tudo certo e a máquina já reconhece seu dispositivo (**testando** no prompt de comando):
![](https://raw.githubusercontent.com/massami/debug-on-device-browser/master/5.0.png?v20200827)

6. Em seu desktop, acesse a URL **chrome://inspect/#devices** pelo Google Chrome. Se tudo deu certo, seu dispositivo deve ser listado, já permitindo inspecionar janelas do Google Chrome abertas nele:
![](https://raw.githubusercontent.com/massami/debug-on-device-browser/master/6.0.png?v20200827)

7. Clicando em **inspecionar** você poderá depurar seu código javascript, inspecionar elementos HTML normalmente como se estiver no seu desktop:
![](https://raw.githubusercontent.com/massami/debug-on-device-browser/master/7.0.png?v20200827)

That's all folks!!

### Referências:
_https://developers.google.com/web/tools/chrome-devtools/remote-debugging_