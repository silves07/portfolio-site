# Portfólio Pessoal - {{NOME_PESSOA}}

Um portfólio profissional moderno e responsivo para freelancers, desenvolvedores e designers. Desenvolvido com HTML5 semântico, CSS3 moderno e JavaScript vanilla, sem dependências externas.

## 🎨 Características

- **Design Moderno**: Dark elegante com acentos neon (verde #64FFDA)
- **Responsivo**: Mobile-first, otimizado para todos os dispositivos
- **Animações Suaves**: Starfield canvas no hero, fade-in em seções, transições de 200-400ms
- **Acessibilidade**: Contraste AA, navegação por teclado, ARIA labels
- **SEO Otimizado**: Meta tags, Open Graph, Twitter Cards, JSON-LD
- **Performance**: Lighthouse alvo ≥ 90 em todas as categorias
- **Sem Dependências**: Apenas Google Fonts e imagens placeholder

## 📋 Seções

1. **Hero** - Headline forte com starfield canvas animado
2. **Sobre Mim** - Resumo, foto/avatar e grid de skills
3. **Serviços** - 6 serviços principais com descrições
4. **Projetos** - Grade com 6 projetos recentes
5. **Contato** - Formulário, WhatsApp, e-mail e redes sociais
6. **Rodapé** - Informações de copyright

## 🚀 Como Publicar no GitHub Pages

### Passo 1: Criar um Repositório no GitHub

1. Acesse [github.com/new](https://github.com/new)
2. Nome do repositório: `portfolio-site`
3. Descrição: "Portfólio profissional de {{NOME_PESSOA}}"
4. Escolha "Public"
5. Clique em "Create repository"

### Passo 2: Fazer Push do Código

```bash
# Clone este repositório (ou inicialize um novo)
cd portfolio-site

# Configure seu usuário Git
git config user.name "Seu Nome"
git config user.email "seu-email@example.com"

# Adicione todos os arquivos
git add .

# Faça o commit
git commit -m "Initial commit: Portfolio site"

# Adicione o remote (substitua SEU_USUARIO)
git remote add origin https://github.com/SEU_USUARIO/portfolio-site.git

# Faça push para a branch main
git branch -M main
git push -u origin main
```

### Passo 3: Ativar GitHub Pages

1. Vá para as configurações do repositório
2. Acesse **Settings** → **Pages**
3. Em "Source", selecione **main** (branch)
4. Em "Folder", selecione **/ (root)**
5. Clique em "Save"

Seu site estará disponível em: `https://SEU_USUARIO.github.io/portfolio-site/`

## 📝 Personalizando o Conteúdo

Abra `index.html` e procure pelos placeholders:

- `{{NOME_PESSOA}}` - Seu nome completo
- `{{SERVICO_PRINCIPAL}}` - Seu serviço principal
- `{{CIDADE}}` - Sua cidade
- `{{ENDERECO}}` - Seu endereço
- `{{WHATSAPP}}` - Seu número WhatsApp (sem formatação: 11999999999)
- `{{EMAIL}}` - Seu e-mail

Substitua todos esses placeholders pelos seus dados reais.

## 🎯 Checklist de Qualidade

- ✅ Responsivo (mobile/tablet/desktop)
- ✅ Lighthouse ≥ 90/90/90/90
- ✅ Acessibilidade WCAG AA
- ✅ SEO básico + Open Graph + JSON-LD
- ✅ Links WhatsApp e mailto funcionando
- ✅ Animações suaves e micro-interações
- ✅ Sem dependências externas
- ✅ Código semântico e bem estruturado

## 📁 Estrutura de Arquivos

```
portfolio-site/
├── index.html          # Arquivo HTML principal
├── style.css           # Estilos CSS
├── script.js           # JavaScript vanilla
├── README.md           # Este arquivo
├── LICENSE             # Licença MIT
├── robots.txt          # Configuração para bots
├── sitemap.xml         # Mapa do site
└── assets/             # Pasta para imagens e ícones
    ├── favicon.svg     # Ícone do site
    └── images/         # Imagens do portfólio
```

## 🛠️ Tecnologias Utilizadas

- **HTML5** - Semântico e acessível
- **CSS3** - Flexbox, Grid, variáveis CSS
- **JavaScript** - Vanilla, sem frameworks
- **Google Fonts** - Montserrat e Inter
- **Canvas 2D** - Starfield animado

## 🎨 Cores

- **Primária**: #64FFDA (Cyan neon)
- **Acentuada**: #00BFA6 (Teal)
- **Fundo**: #0a0e27 (Dark blue)
- **Cards**: #1a1f3a (Dark blue lighter)

## 📱 Breakpoints

- **Mobile**: até 480px
- **Tablet**: 481px a 768px
- **Desktop**: 769px a 1200px
- **Large**: acima de 1200px

## 🔍 SEO

O site inclui:
- Meta tags descritivas
- Open Graph para redes sociais
- Twitter Cards
- JSON-LD estruturado
- Sitemap.xml
- Robots.txt

## 📄 Licença

Este projeto está licenciado sob a Licença MIT - veja o arquivo `LICENSE` para detalhes.

## 💡 Dicas

- Substitua as imagens placeholder por suas próprias fotos
- Atualize os links de redes sociais (LinkedIn, GitHub)
- Customize as cores no `:root` do CSS se desejar
- Teste a responsividade em diferentes dispositivos
- Use o Google PageSpeed Insights para otimizar ainda mais

## 🤝 Suporte

Para dúvidas ou sugestões, abra uma issue no repositório ou entre em contato via WhatsApp.

---

Desenvolvido com ❤️ e muito código.

