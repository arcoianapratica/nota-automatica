# Nota automática

A foto da nota, enviada por um formulário do Google, vira uma linha na planilha. Código do vídeo do canal [Arco | IA na Prática](https://www.youtube.com/@oarcoia).

## Como instalar
1. Crie uma planilha no Google Sheets. Em Arquivo > Configurações, escolha a localidade Brasil.
2. Em Ferramentas > Criar um formulário, deixe uma pergunta do tipo **Upload de arquivo**, obrigatória, só com imagem e PDF. Publique.
3. Na planilha, abra Extensões > Apps Script, apague o que estiver lá, cole o conteúdo de [`Code.gs`](Code.gs) e salve.
4. Crie uma chave no [Google AI Studio](https://aistudio.google.com/api-keys).
5. Recarregue a planilha. No menu **Nota automática**, clique em **1. Salvar chave**. Na primeira vez, o Google pede autorização:
   - Em "Autorização obrigatória", clique em **OK**.
   - Em "O Google não verificou este app", leia o aviso. Se você confia no código, clique em **Acessar (nome do projeto) (não seguro)**.
   - Marque **Selecionar tudo** e clique em **Continuar**. Os textos podem mudar de uma conta para outra.
   - Cole a chave na janela que abre e clique em **OK**. Depois, no mesmo menu, clique em **2. Ligar**.
6. Abra o link do formulário no celular e envie a foto.

Para testar, use [`cupom-exemplo.png`](cupom-exemplo.png). A loja e a compra são inventadas.

## Antes de usar com notas de verdade
- **No plano grátis do Gemini**, o Google pode usar o conteúdo enviado, revisores podem vê-lo, e os [termos](https://ai.google.dev/gemini-api/terms) pedem para não enviar dados pessoais. Para notas reais, ative o [plano pago](https://ai.google.dev/gemini-api/docs/billing).
- **Trate a chave como senha.** Não publique nem mande por mensagem.
- **Confira os valores.** A IA pode errar. A coluna Situação mostra "CONFERIR" quando falta um dado ou a soma não fecha, mas "OK" não é garantia.
- O script pede acesso ao Drive para abrir a foto, à planilha para escrever a linha, à internet para falar com o Gemini e permissão para rodar quando a planilha está fechada.

Testado em 29/12/2026 com um cupom fictício, enviado de um iPhone. Não testado no Android.

Para parar, use **Nota automática > Desligar**.
