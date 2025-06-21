## Pré requisitos:
Para rodar o GlobalMotors localmente, os seguintes pré requisitos devem ser seguidos:

* Ferramentas que precisam ser instaladas: 
  * Node.js: Para rodar o front end com React Native - [Instalação](https://nodejs.org/en/download) 
  * Um emulador :
    >Android Studio (Android)

    >Xcode (Caso tiver produtos Apple)

    > Ou use seu smartphone como tela, podendo usar o aplicativo Expo Go ou conectando o cabo USB no computador e usando através do Android Studio


## Passo a passo de instalação:

1. Clone o repositório Github
2. Instale as dependências:
    
    `npx expo prebuild`

    `npm install`

    `npx expo install`
3. Execute: 

    `cd android`

    `gradlew clean`

    `cd ..`

    `npm install @react-navigation/bottom-tabs`

    `npx expo install react-native-screens react-native-safe-area-context react-native-gesture-handler`

    `npm install @react-native-community/datetimepicker --save`

4. Com um emulador (Android Studio) ou um celular android conectado via cabo USB aberto, rode:

    `npx expo run:android`

4.1. Se for um dispositivo MacOS com Xcode instalado, rode:

     `npx expo run:ios`