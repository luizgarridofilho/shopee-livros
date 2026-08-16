# 📚 Cadastrador de Livros para Shopee

Web App leve e responsivo projetado para automatizar o cadastro de livros usados em massa na Shopee. A aplicação lê o código de barras (ISBN) através da câmera do celular, busca automaticamente os metadados da obra na **Google Books API** e gera um arquivo CSV pronto para importação na Central do Vendedor.

---

## ✨ Funcionalidades

- **Leitura via Câmera:** Escaneamento rápido de códigos de barras (ISBN/EAN) utilizando a biblioteca `html5-qrcode`.
- **Preenchimento Automático:** Consulta instantânea à Google Books API para extrair Título, Autor, Editora, Ano e Sinopse.
- **Prevenção de Duplicatas:** Bloqueia a leitura repetida do mesmo ISBN na mesma sessão.
- **Formatação para Marketplace:** Constrói títulos otimizados para busca e descrições estruturadas com ficha técnica completa.
- **Exportação CSV em Massa:** Gera arquivo formatado compatível com o modelo de publicação em massa da Shopee.
- **PWA Ready:** Pode ser instalado como aplicativo na tela inicial do Android via Google Chrome.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5 & CSS3:** Interface moderna, responsiva e otimizada para smartphones.
- **JavaScript (Vanilla):** Lógica assíncrona para requisições à API e manipulação do DOM.
- **Html5-Qrcode:** Biblioteca JavaScript para captura de vídeo e decodificação de códigos de barras.
- **Google Books API:** Base pública de dados para consulta e catalogação de metadados literários.

---

## 🚀 Como Usar

1. **Acessar a Aplicação:** Abra o link publicado no GitHub Pages pelo navegador do celular.
2. **Permissão da Câmera:** Clique em **"Iniciar Câmera / Escanear"** e conceda acesso à câmera do smartphone.
3. **Escanear Livros:** Aponte a câmera para os códigos de barras dos livros em sequência. Os dados aparecerão na lista inferior instantaneamente.
4. **Exportar Arquivo:** Ao finalizar a pilha de livros, clique em **"Baixar CSV para Shopee"**.
5. **Publicar na Shopee:**
   - Acesse a **Central do Vendedor Shopee** no computador.
   - Vá em **Produtos > Publicação em Massa**.
   - Importe a planilha com os dados gerados e adicione as fotos dos exemplares.

---

## 📄 Licença

Este projeto está sob a licença [GNU General Public License v3.0](LICENSE).
