Gerar APK Live Interativa

on:
  workflow_dispatch:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Baixar projeto
        uses: actions/checkout@v4

      - name: Configurar Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Configurar Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Extrair projeto
        run: |
          mkdir projeto
          unzip Live_Interativa_projeto_atualizado.zip -d projeto
          PKG=$(find projeto -name package.json -print -quit)
          echo "APP_DIR=$(dirname "$PKG")" >> $GITHUB_ENV

      - name: Preparar Android
        working-directory: ${{ env.APP_DIR }}
        run: |
          npm install
          npm install @capacitor/android
          if [ ! -d android ]; then npx cap add android; fi
          npx cap sync android

      - name: Compilar APK
        working-directory: ${{ env.APP_DIR }}/android
        run: |
          chmod +x gradlew
          ./gradlew assembleDebug

      - name: Disponibilizar APK
        uses: actions/upload-artifact@v4
        with:
          name: Live-Interativa-APK
          path: ${{ env.APP_DIR }}/android/app/build/outputs/apk/debug/app-debug.apk
