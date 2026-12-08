[readme_drip_burguer_ice_lounge.md](https://github.com/user-attachments/files/36051465/readme_drip_burguer_ice_lounge.md)
# 🍔 Drip Burguer & ❄️ ICE Lounge

Interface web de alta fidelidade que une duas identidades visuais contrastantes em uma mesma experiência de navegação: a **Drip Burguer** (tema *Fogo/Urbano*, focado em hambúrgueres artesanais) e a **ICE Lounge** (tema *Gelo/Refrescante*, focado em sobremesas geladas).

---

## ✨ Funcionalidades e Páginas

O projeto é composto por 4 telas principais interligadas:

- **Drip Burguer (`index.html`)**: Página principal com tema escuro e destaques em laranja (`#ff5a1f`). Apresenta seção *Hero*, catálogo com 6 opções de hambúrgueres artesanais e rodapé institucional.
- **ICE Lounge (`ice.html`)**: Vitrine dedicada às sobremesas geladas, com tema escuro e destaques em azul glacial (`#1da1f2`). Conta com *Hero* exclusivo, catálogo com 6 produtos e navegação direta de volta para a Drip Burguer.
- **Detalhes de Compra — Drip (`compradrip.html`)**: Página de produto com card em destaque, avaliação em estrelas, descrição, preço e ações de compra/favoritar (exibindo o item *O Burker 777-666*).
- **Detalhes de Compra — ICE (`compraice.html`)**: Página de produto estilizada com a identidade da ICE Lounge (exibindo o item *Cole Palmer*).

---

## 🎨 Identidade Visual

O design utiliza **CSS Custom Properties (Variáveis CSS)** para manter consistência e facilitar a alternância entre os temas:

| Tema | Paleta Principal | Destaque (Accent) | Proposta |
| :--- | :--- | :--- | :--- |
| **Drip Burguer** | `#0b0d10` / `#171a20` | `#ff5a1f` (Laranja Fogo) | Sabor urbano e suculência |
| **ICE Lounge** | `#090c10` / `#151b23` | `#1da1f2` (Azul Gelo) | Refrescância e cremosidade |

---

## 🛠️ Tecnologias Utilizadas

- **HTML5**: Marcação semântica (`header`, `main`, `section`, `article`, `footer`) e atributos de acessibilidade (`aria-label`, `aria-hidden`).
- **CSS3**:
  - Layout responsivo com **CSS Grid** e **Flexbox**.
  - Variáveis CSS (`:root`) para tokens de cores, tipografia e espaçamentos.
  - Efeitos de brilho (*glow*) com `radial-gradient` e `box-shadow`.
  - Media queries para adaptação em tablets e dispositivos móveis.

---

## 📁 Estrutura do Projeto

```text
.
├── index.html               # Página inicial — Drip Burguer
├── ice.html                 # Página — ICE Lounge
├── compradrip.html          # Página de detalhes/compra — Drip Burguer
├── compraice.html           # Página de detalhes/compra — ICE Lounge
└── src/
    ├── Styles/
    │   ├── global.css       # Reset e tokens globais
    │   ├── styles.css       # Estilos da página Drip Burguer
    │   ├── ice.css          # Estilos da página ICE Lounge
    │   ├── compradrip.css   # Estilos da tela de compra Drip
    │   └── compraice.css    # Estilos da tela de compra ICE
    └── assets/
        └── images/          # Logotipos e imagens dos produtos (SVG/JPG)
```

---

## 🚀 Como Executar o Projeto

Por ser um projeto estático em HTML e CSS puro, não é necessário instalar dependências:

1. **Clone o repositório** (ou baixe os arquivos):
   ```bash
   git clone <url-do-repositorio>
   ```
2. **Abra o projeto**:
   - Dê um duplo clique no arquivo `index.html` para abri-lo diretamente no navegador, **ou**
   - Utilize uma extensão como o **Live Server** no VS Code para visualizar com recarregamento automático.

---

## 📌 Próximos Passos (Sugestões de Evolução)

- Corrigir o link do botão **COMPRAR** do primeiro item em `index.html` para apontar diretamente para `compradrip.html`.
- Adicionar interatividade com **JavaScript** (carrinho de compras, favoritar itens, carrossel funcional nos indicadores do catálogo e modais de Login/Cadastro).
- Implementar um menu hambúrguer para navegação em telas menores (`max-width: 540px`).
