BIG LOVE — gerar APK pelo GitHub Actions (sem computador)

1. Crie um repositório no GitHub chamado BIG-LOVE-ANDROID.
2. Envie TODOS os arquivos e pastas deste pacote para a raiz do repositório. Não envie a pasta externa BIG_LOVE_Android_preparacao como uma pasta adicional; envie o conteúdo dela.
3. Abra a aba Actions do repositório e permita a execução de workflows, se o GitHub pedir.
4. A automação "Gerar APK BIG LOVE" também inicia automaticamente quando você envia arquivos para a branch main. Você pode abrir Actions > Gerar APK BIG LOVE > Run workflow para iniciar manualmente.
5. Espere a execução ficar verde (sucesso).
6. Abra a execução concluída e procure Artifacts. Baixe BIG-LOVE-APK-debug.zip.
7. Extraia esse ZIP no celular e instale app-debug.apk. Se o Android perguntar, permita a instalação dessa origem.

IMPORTANTE:
- Este fluxo gera um APK DEBUG para teste, não uma versão assinada para publicar na Play Store.
- O arquivo deste pacote ainda depende de configurar e testar o Firebase. O APK pode abrir, mas login/salas podem não funcionar até o Firebase estar configurado corretamente.
- Não publique senhas, tokens privados ou arquivos de chave de serviço.
- O projeto atual não implementa áudio nem vídeo ao vivo.
