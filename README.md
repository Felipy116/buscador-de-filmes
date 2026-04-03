# 🎬 CINESCOPE — Explore o Universo Cinematográfico

![Preview do Projeto](./preview.png)

> **CINESCOPE** é uma plataforma moderna e responsiva para apaixonados por cinema. Através da poderosa API do [The Movie Database (TMDB)](https://www.themoviedb.org/), o projeto oferece uma experiência de busca fluida, intuitiva e repleta de informações relevantes sobre filmes de todo o mundo.

---

## ✨ Funcionalidades Principais

- 🔍 **Busca Inteligente**: Pesquise qualquer filme por título com resultados em tempo real.
- ❤️ **Sistema de Favoritos**: Salve seus títulos preferidos com persistência local (`LocalStorage`).
- 📱 **Design Responsivo**: Experiência visual impecável em desktops, tablets e smartphones.
- 🏢 **Detalhes Completos (Modais)**:
  - Sinopses detalhadas.
  - Informações de ano, duração e gêneros.
  - **Onde Assistir**: Integração para mostrar provedores de streaming (Netflix, Prime, Disney+, etc.) disponíveis no Brasil.
- 🎨 **Feedback Visual**: Estados de carregamento (*spinners*), estados vazios (*empty states*) e notificações via *Toast*.

---

## 🛠️ Tecnologias Utilizadas

Este projeto foi construído utilizando as melhores práticas de desenvolvimento **Vanilla** (sem frameworks), focando em performance e arquitetura limpa:

- **HTML5**: Estrutura semântica e acessível.
- **CSS3 (Moderno)**: Uso de Variáveis, Flexbox, Grid e animações refinadas.
- **JavaScript (ES6+)**: 
  - Lógica organizada via **SRP** (Single Responsibility Principle).
  - Consumo de API via `Fetch`.
  - Manipulação assíncrona (`Async/Await`).
- **TMDB API**: Fonte de dados cinematográficos em tempo real.
- **Google Fonts**: Tipografias selecionadas (*Bebas Neue*, *DM Sans*).

---

## 🚀 Como Executar o Projeto

1. **Clone o repositório**:
   ```bash
   git clone https://github.com/SEU_USUARIO/nome-do-repositorio.git
   ```

2. **Acesse a pasta**:
   ```bash
   cd "Buscador de filmes (API real)"
   ```

3. **Abra o `index.html`**:
   Basta abrir o arquivo diretamente no navegador ou utilizar a extensão **Live Server** no VS Code para uma melhor experiência de desenvolvimento.

---

## 🏗️ Estrutura do Código

Para este projeto, apliquei uma estrutura baseada em módulos lógicos, visando escalabilidade e facilidade de manutenção:

- `CONFIG`: Gerenciamento de chaves e URLs base.
- `STATE`: Controle de estado da aplicação (favoritos e resultados atuais).
- `FavoritesManager`: Lógica dedicada ao armazenamento e manipulação de favoritos.
- `MovieService`: Encapsulamento de todas as chamadas à API externa.
- `UIManager`: Controle total da interface e renderização dinâmica.
- `ModalManager`: Gerenciamento especializado para a visualização de detalhes.

---

## 📄 Licença

Este projeto está sob a licença MIT. Sinta-se à vontade para clonar, estudar e utilizar em seu portfólio.

---

<p align="center">Desenvolvido com ❤️ por <strong>Felipy Aguiar</strong></p>
"# buscador-de-filmes" 
