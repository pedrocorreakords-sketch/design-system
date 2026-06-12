# Kords Academy — Design System
> Documento de referência da identidade visual e guidelines da marca Kords.  
> Versão: 1.0 | Última atualização: junho 2026

---

## 1. Identidade da Marca

**Kords Academy** é uma plataforma brasileira de educação musical online. Oferece cursos de violão, piano, canto, bateria e sanfona/acordeão (via @kords e @fisarmonica).

### Personalidade da Marca
- **Acessível** — música para todo mundo, não só para quem já sabe
- **Vibrante** — energia e entusiasmo no aprendizado
- **Brasileiro** — conectado à cultura musical do Brasil
- **Moderno** — plataforma digital, experiência fluida

### Posicionamento
> "A Kords torna o aprendizado de música acessível, divertido e eficiente para qualquer pessoa, em qualquer nível."

---

## 2. Logo

### Uso Principal
- Arquivo: `kords-logo.svg` (variação única)
- **Versão clara:** uso sobre fundos escuros (`#0D0D0D`, `#5E50A1`)
- **Versão escura:** uso sobre fundos claros e neutros

### Zona de Proteção
Manter espaço mínimo ao redor do logo equivalente à altura da letra "K" do logotipo.

### O que evitar
- Não distorcer proporções
- Não aplicar filtros ou efeitos
- Não usar sobre fundos com baixo contraste
- Não recolorir sem aprovação

---

## 3. Cores

### Paleta Principal

| Nome             | Hex       | Uso                                              |
|------------------|-----------|--------------------------------------------------|
| **Roxo Kords**   | `#5E50A1` | Cor primária — CTAs, links, destaques de UI      |
| **Verde Elétrico** | `#C8F135` | Cor de acento — badges, highlights, hover states |
| **Preto Profundo** | `#0D0D0D` | Fundos principais, modo escuro                  |
| **Branco Puro**  | `#FFFFFF`  | Texto sobre fundos escuros, fundos de cards      |

### Paleta de Suporte

| Nome             | Hex       | Uso                                              |
|------------------|-----------|--------------------------------------------------|
| **Roxo Claro**   | `#8070C8` | Estados hover do primário, bordas sutis          |
| **Roxo Escuro**  | `#3D3470` | Estados pressed, variações de profundidade       |
| **Cinza Escuro** | `#1A1A1A` | Fundos secundários, superfícies de cards escuros |
| **Cinza Médio**  | `#4A4A4A` | Texto secundário, ícones desativados             |
| **Cinza Claro**  | `#E5E5E5` | Bordas, divisores, fundos de inputs              |

### Regras de Uso
- O **Roxo Kords** é a cor de ação: botões primários, links, estados ativos.
- O **Verde Elétrico** é reservado para **destaque pontual** — não usar como fundo em grandes áreas.
- O fundo padrão da plataforma é escuro (`#0D0D0D` ou `#1A1A1A`).
- Texto sobre fundo escuro: sempre `#FFFFFF` ou `#E5E5E5`.
- Nunca usar Verde Elétrico como cor de texto em tamanho pequeno (baixo contraste).

### Tokens CSS

```css
:root {
  /* Brand */
  --color-primary:        #5E50A1;
  --color-primary-light:  #8070C8;
  --color-primary-dark:   #3D3470;
  --color-accent:         #C8F135;

  /* Neutrals */
  --color-bg:             #0D0D0D;
  --color-surface:        #1A1A1A;
  --color-border:         #2E2E2E;
  --color-text:           #FFFFFF;
  --color-text-secondary: #A0A0A0;
  --color-muted:          #4A4A4A;
}
```

---

## 4. Tipografia

### Família Principal
**Simply** — fonte primária da Kords, usada em títulos, subtítulos e elementos de marca.

> Para uso web: fazer embed via `@font-face`. Para fallback, usar `sans-serif`.

### Hierarquia Tipográfica

| Nível     | Tamanho | Peso     | Uso                          |
|-----------|---------|----------|------------------------------|
| Display   | 48–64px | Bold 700 | Headlines de hero, banners   |
| H1        | 36px    | Bold 700 | Títulos de página            |
| H2        | 28px    | SemiBold 600 | Títulos de seção          |
| H3        | 22px    | SemiBold 600 | Subtítulos, cards          |
| Body      | 16px    | Regular 400 | Texto corrido, descrições  |
| Small     | 14px    | Regular 400 | Labels, legendas, meta     |
| Caption   | 12px    | Regular 400 | Texto auxiliar, tooltips   |

### Tokens CSS

```css
:root {
  --font-family:    'Simply', sans-serif;
  --font-display:   clamp(48px, 6vw, 64px);
  --font-h1:        36px;
  --font-h2:        28px;
  --font-h3:        22px;
  --font-body:      16px;
  --font-small:     14px;
  --font-caption:   12px;

  --weight-regular:  400;
  --weight-semibold: 600;
  --weight-bold:     700;

  --line-height-tight:  1.2;
  --line-height-normal: 1.5;
  --line-height-loose:  1.8;
}
```

---

## 5. Espaçamento

Sistema baseado em múltiplos de **4px**.

| Token        | Valor | Uso                              |
|--------------|-------|----------------------------------|
| `--space-1`  | 4px   | Micro — gap interno de ícones    |
| `--space-2`  | 8px   | XS — padding de badges, chips    |
| `--space-3`  | 12px  | SM — gap entre elementos inline  |
| `--space-4`  | 16px  | MD — padding interno de cards    |
| `--space-5`  | 24px  | LG — espaço entre componentes    |
| `--space-6`  | 32px  | XL — separação de seções         |
| `--space-7`  | 48px  | 2XL — espaço entre blocos        |
| `--space-8`  | 64px  | 3XL — padding de hero sections   |

```css
:root {
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 24px;
  --space-6: 32px;
  --space-7: 48px;
  --space-8: 64px;
}
```

---

## 6. Componentes

### Botões

**Primário** — ação principal da tela
```css
background: var(--color-primary);
color: #FFFFFF;
border-radius: 8px;
padding: 12px 24px;
font-weight: 600;
font-size: 16px;

/* Hover */
background: var(--color-primary-light);

/* Pressed */
background: var(--color-primary-dark);
```

**Acento** — ação de destaque máximo (usar com moderação)
```css
background: var(--color-accent);
color: #0D0D0D;
border-radius: 8px;
padding: 12px 24px;
font-weight: 700;
```

**Secundário / Outline**
```css
background: transparent;
color: var(--color-primary-light);
border: 1.5px solid var(--color-primary);
border-radius: 8px;
padding: 12px 24px;
```

**Ghost**
```css
background: transparent;
color: var(--color-text);
border: none;
padding: 12px 24px;

/* Hover */
background: rgba(255, 255, 255, 0.05);
```

---

### Inputs

```css
background: var(--color-surface);
border: 1.5px solid var(--color-border);
border-radius: 8px;
padding: 12px 16px;
color: var(--color-text);
font-size: 16px;

/* Focus */
border-color: var(--color-primary);
outline: none;
box-shadow: 0 0 0 3px rgba(94, 80, 161, 0.25);
```

---

### Cards

```css
background: var(--color-surface);
border: 1px solid var(--color-border);
border-radius: 12px;
padding: var(--space-5);

/* Hover (cards clicáveis) */
border-color: var(--color-primary);
box-shadow: 0 4px 24px rgba(94, 80, 161, 0.15);
```

---

### Badges / Tags

```css
/* Padrão */
background: rgba(94, 80, 161, 0.15);
color: var(--color-primary-light);
border-radius: 999px;
padding: 4px 12px;
font-size: 12px;
font-weight: 600;

/* Destaque (acento) */
background: rgba(200, 241, 53, 0.15);
color: var(--color-accent);
```

---

## 7. Iconografia

- Usar biblioteca com estilo **outline/lineal** (ex: Lucide, Phosphor, Feather)
- Tamanho padrão: **20px** em UI, **24px** em CTAs e destaques
- Cor: herda da cor do texto ou usa `var(--color-primary-light)` para ícones decorativos
- Evitar ícones filled misturados com outline na mesma tela

---

## 8. Tom de Voz

### Adjetivos que guiam a escrita
Animado, direto, acolhedor, brasileiro, sem enrolação.

### Regras
- Falar como uma pessoa, não como uma empresa
- Evitar palavras difíceis ou formais sem necessidade
- Usar verbos de ação nos CTAs ("Comece agora", "Toque sua primeira música")
- Celebrar o progresso do aluno, não só vender o produto

### Exemplos

| ❌ Evitar | ✓ Usar |
|-----------|--------|
| "Acesse nossa plataforma de ensino musical" | "Comece a tocar hoje" |
| "Utilizamos metodologias pedagógicas avançadas" | "A gente te ensina do zero, mesmo quem nunca tocou" |
| "Aproveite nossas ofertas exclusivas" | "Assine por menos do que uma pizza" |
| "Cadastre-se para obter acesso" | "Crie sua conta grátis" |

---

## 9. Redes Sociais

| Plataforma  | Handle            | Produto            |
|-------------|-------------------|--------------------|
| Instagram   | @kords            | Violão, piano, etc.|
| TikTok      | @kords            | Violão, piano, etc.|
| YouTube     | @kords            | Violão, piano, etc.|
| Instagram   | @fisarmonica      | Sanfona/Acordeão   |
| TikTok      | @fisarmonica      | Sanfona/Acordeão   |
| YouTube     | @fisarmonica      | Sanfona/Acordeão   |

### Guidelines de Conteúdo
- **Fundo escuro** é o padrão visual das peças de mídia social
- Verde Elétrico (`#C8F135`) como cor de acento em elementos destacados
- Fontes grandes e legíveis para vídeos curtos (TikTok/Reels)
- Evitar poluição visual — máximo de 2 cores de destaque por peça

---

## 10. Checklist de Consistência

Antes de publicar qualquer material visual:

- [ ] As cores usadas estão dentro da paleta definida?
- [ ] A tipografia usada é Simply (ou fallback correto)?
- [ ] O contraste de texto atende WCAG AA (mínimo 4.5:1)?
- [ ] O logo está na versão correta para o fundo usado?
- [ ] O tom de voz do copy está alinhado com os guidelines?
- [ ] Verde Elétrico está sendo usado com moderação (sem grandes fundos)?
- [ ] Ícones são todos do mesmo estilo (outline)?

---

*Dúvidas ou atualizações: Pedro — Marketing Digital, Kords Academy*
