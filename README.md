# Frontend Mentor - Social Links Profile

![Social Links Profile Preview](preview.jpg)

## 🌟 Visão Geral

Este é meu projeto do desafio **Social Links Profile** do [Frontend Mentor](https://www.frontendmentor.io). Um card de perfil simples e elegante com links para redes sociais, perfeito para praticar layouts centralizados e efeitos de hover!

## 🛠️ Tecnologias Utilizadas

- HTML5 semântico
- CSS3 customizado
- Flexbox para centralização e layout
- CSS Variables (Custom Properties)
- Google Fonts (Inter)
- Transições e efeitos hover
- Design responsivo

## 💡 O Que Eu Aprendi

### 🎯 Transform - A Propriedade Mágica!

Finalmente entendi a fundo como funciona `transform`! Aprendi que ela manipula elementos **visualmente** sem afetar o layout:

```css
/* Mover elementos */
transform: translate(50px, -20px);  /* X: direita/esquerda, Y: cima/baixo */

/* Aumentar/diminuir */
transform: scale(1.2);  /* 120% do tamanho */

/* Girar */
transform: rotate(45deg);  /* gira 45 graus */

/* Combinar transformações */
transform: translate(-8px, -8px) scale(1.05);
```

**Por que `transform` é melhor que `position`?**
- Não empurra outros elementos
- Performance melhor (usa GPU)
- Perfeito pra animações

### 🎨 Imagens Circulares com `border-radius`

```css
.profile-img {
  width: 88px;
  height: 88px;
  border-radius: 50%;  /* ← 50% = círculo perfeito! */
}
```

### 💚 Efeitos de Hover Interativos

Aprendi a criar botões com transições suaves:

```css
.link-btn {
  background-color: var(--Grey-700);
  transition: background-color 0.3s ease, color 0.3s ease;
}

.link-btn:hover {
  background-color: var(--Green);
  color: var(--Grey-900);
}
```

### 📐 Flexbox - Cada Vez Mais Natural!

Usei Flexbox pra:
- Centralizar o card na tela verticalmente e horizontalmente
- Empilhar os botões com `flex-direction: column`
- Criar espaçamentos uniformes com `gap`

```css
body {
  display: flex;
  justify-content: center;  /* centraliza horizontalmente */
  align-items: center;      /* centraliza verticalmente */
  min-height: 100vh;
}

.social-links {
  display: flex;
  flex-direction: column;  /* empilha verticalmente */
  gap: 16px;              /* espaço entre botões */
}
```

### 🎨 CSS Variables - Organização Pro

```css
:root {
  --Green: hsl(75, 94%, 57%);
  --Grey-700: hsl(0, 0%, 20%);
  --Grey-800: hsl(0, 0%, 12%);
  --Grey-900: hsl(0, 0%, 8%);
}
```

Muito mais fácil manter e ajustar cores!

## 🚀 Desenvolvimento Contínuo

Áreas que quero melhorar:
- [ ] Adicionar animações mais complexas com `@keyframes`
- [ ] Praticar mais `transform` 3D (rotateX, rotateY, translateZ)
- [ ] Explorar `transform-origin` para efeitos mais criativos
- [ ] Estudar Grid Layout para layouts mais complexos
- [ ] Melhorar acessibilidade com ARIA labels

## 🎓 Conceitos Importantes Aprendidos

### Transform vs Position
- **Transform**: Melhor performance, não afeta layout, ideal pra animações
- **Position**: Afeta o fluxo do documento, empurra outros elementos

### Ordem das Transformações Importa!
```css
/* Resultados diferentes: */
transform: rotate(45deg) translate(50px, 0);  /* roda DEPOIS move */
transform: translate(50px, 0) rotate(45deg);  /* move DEPOIS roda */
```

### Flexbox: Eixos Principais
- `justify-content`: controla o **eixo principal** (horizontal por padrão)
- `align-items`: controla o **eixo cruzado** (vertical por padrão)
- `flex-direction: column`: inverte os eixos!

## 🙏 Agradecimentos

- **Frontend Mentor** - Pelos desafios progressivos e bem estruturados
- **Claude** - Por me ensinar os conceitos ao invés de só dar código pronto

## 👨‍💻 Autor

- Frontend Mentor - [@VitorLangkamar](https://www.frontendmentor.io/profile/VitorLangkamar)
- GitHub - [@VitorLangkamar](https://github.com/VitorLangkamar)

---

**"Cada projeto é uma oportunidade de aprender algo novo!"** 🎯
