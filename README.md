# Daniel Solvetes

Aplicativo Android para gerenciar estoque, cardápio, vendas e relatórios em uma única tela de trabalho. A interface usa tema escuro, animações leves e começa sem dados cadastrados para preenchimento manual.

## Recursos

- Cadastro e edição de produtos, categorias, quantidades, preços e estoque mínimo.
- Listas editáveis de sabores de sorvete, sabores de bebidas e coberturas, associadas aos produtos e às vendas.
- Cadastro manual e edição de formas de pagamento, com taxa de máquina configurável para cartão.
- Registro e edição de vendas com sabor, coberturas, taxa descontada e valor líquido exibido nos relatórios.
- Relatórios por período, faturamento, ticket médio e produtos vendidos.
- Exportação CSV e backup/restauração JSON.
- Armazenamento local no aparelho; os dados não são enviados a um servidor.
- Nome fixo do app: **Daniel Solvetes**.

## APK

O GitHub Actions compila automaticamente um APK de depuração quando os arquivos do app mudam. Abra a aba **Actions**, selecione **Android APK - Daniel Solvetes** e baixe o artefato **Daniel-Solvetes-debug-apk** da execução concluída. O artefato contém `app-debug.apk` e fica disponível por 30 dias.

## Desenvolvimento

Requisitos: Node.js 22+, Java 21+ e Android SDK. Para gerar localmente:

```sh
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

Os arquivos web estão em `www/`. As informações começam vazias, podem ser editadas no app e permanecem salvas localmente neste aparelho. Faça backups antes de trocar de aparelho ou apagar os dados do aplicativo.
