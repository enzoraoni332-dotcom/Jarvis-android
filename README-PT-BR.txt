J.A.R.V.I.S. — PROJETO ANDROID 0.1

PROJETO PARA O SAMSUNG GALAXY A14

O QUE ESTA VERSÃO FAZ
- Interface Android nativa inspirada no JARVIS.
- Solicita permissão de microfone ao Android.
- Usa o serviço SpeechRecognizer do Android para reconhecer português (pt-BR).
- Responde com TextToSpeech em português.
- Informa hora e data no fuso America/Manaus.
- Aceita texto digitado.
- Inclui GitHub Actions para compilar o APK automaticamente.

LIMITAÇÕES IMPORTANTES
- Esta é uma primeira base funcional, não o JARVIS completo.
- Ainda não está conectada a um modelo de IA online; perguntas gerais recebem uma resposta de demonstração.
- Não fica ouvindo continuamente em segundo plano.
- O reconhecimento depende de um serviço de voz instalado no Android (normalmente Google) e pode exigir internet.
- O APK será gerado pelo GitHub Actions depois que todos os arquivos forem enviados ao repositório.

COMPILAÇÃO PELO GITHUB
1. Envie o CONTEÚDO desta pasta para a raiz do repositório GitHub (não envie a pasta externa como uma subpasta).
2. Confirme que o arquivo .github/workflows/android.yml está no caminho indicado.
3. Abra a aba Actions e execute “Construir JARVIS Android” usando Run workflow, ou faça um commit na branch main.
4. Quando a execução ficar verde, abra a execução e baixe o artefato “JARVIS-APK”.
5. Extraia o ZIP do artefato e instale o APK no Galaxy A14. Autorize a instalação quando o Android solicitar.

CONFIGURAÇÃO
- Package: com.jarvis.assistant
- Min Android: 7.0 (API 24)
- Compile SDK: 35
- Idioma de voz: pt-BR
- Fuso horário: America/Manaus
- Android Gradle Plugin: 8.7.3
- Gradle: 8.9
- Java: 17

SEGURANÇA E PRÓXIMAS ETAPAS
- Não coloque chaves secretas de APIs dentro do APK ou do repositório.
- Para adicionar IA online, conectaremos um backend seguro.
- Ativação por voz em segundo plano exige implementação e permissões específicas do Android.
