# 🚀 GUIA DE DEPLOY - Théo Henrique Fotografias

**Status:** ✅ Site 100% pronto para publicação online

---

## OPÇÃO 1: NETLIFY (⭐ RECOMENDADO - Mais Fácil)

### Passo 1: Criar Conta
1. Acesse: https://netlify.com
2. Clique em "Sign up" (canto superior direito)
3. Use seu Gmail ou crie email
4. Confirme email

### Passo 2: Upload do Site
1. Na página inicial, você verá "Deploy manually" ou "Drag and drop"
2. **Arraste a pasta `site` completa** para a área indicada
3. Espere o upload completar (30 segundos - 2 minutos)
4. Pronto! Seu site estará online em: `https://seu-site-aleatorio.netlify.app`

### Passo 3: Compartilhar Link
- Seu link está pronto para compartilhar!
- Qualquer pessoa consegue acessar de qualquer dispositivo
- Exemplo: `https://theo-fotografias.netlify.app`

### Passo 4: (Opcional) Personalizar Domínio
1. Na dashboard do Netlify, vá em "Site settings"
2. Clique em "Change site name"
3. Digite um nome legal (ex: `theo-fotografias`)
4. Será: `https://theo-fotografias.netlify.app`

---

## OPÇÃO 2: VERCEL (Também Excelente)

### Passo 1: Criar Conta
1. Acesse: https://vercel.com
2. Clique em "Sign Up"
3. Use Gmail ou GitHub

### Passo 2: Fazer Upload
1. Clique em "New Project"
2. Escolha "Other"
3. Arraste a pasta `site`
4. Clique em "Deploy"

### Resultado
- Link instantâneo para seu site
- Exemplo: `https://theo-fotografias.vercel.app`

---

## OPÇÃO 3: GITHUB PAGES (Controle Total + Gratuito)

### Passo 1: Criar Conta GitHub
1. Acesse: https://github.com
2. Clique em "Sign up"
3. Complete o cadastro

### Passo 2: Criar Repositório
1. Clique no ➕ (canto superior)
2. "New repository"
3. Nome: `seu-usuario.github.io` (substitua "seu-usuario" por seu nome GitHub)
4. Clique "Create repository"

### Passo 3: Fazer Upload
1. No repositório criado, clique "Add file" → "Upload files"
2. Arraste TODOS os arquivos da pasta `site`
3. Clique em "Commit changes"

### Resultado
- Site em: `https://seu-usuario.github.io`
- Exemplo: `https://theohenrique.github.io`

---

## ⏰ PRÓXIMO: DOMÍNIO PERSONALIZADO

**Quando estiver online**, você pode:

### 1. Registrar Domínio
- Vá em: [Registro.br](https://registro.br) (para .com.br)
- Ou: [Namecheap.com](https://namecheap.com) (internacional)
- Procure: `theohenriquefotografias.com`
- Preço: ~R$40-100/ano

### 2. Conectar ao Netlify/Vercel
- Dentro do Netlify/Vercel
- Vá em "Domain settings"
- Adicione seu domínio
- Siga as instruções para apontar DNS
- Pronto! Seu domínio personalizado está funcionando

---

## 📋 CHECKLIST DE DEPLOY

**Site pronto para publicar:**
- ✅ index.html (completo e funcional)
- ✅ Pasta `/images/` com todas as fotos (foto1-10, santo1-10, aleatoria1-10)
- ✅ .htaccess (segurança servidor)
- ✅ manifest.json (PWA mobile)
- ✅ robots.txt (SEO)
- ✅ sitemap.xml (SEO)
- ✅ .gitignore (segurança)
- ✅ SECURITY.md (documentação)
- ✅ README.md (instruções)
- ✅ MELHORIAS.md (histórico)

---

## 🎯 RESUMO RÁPIDO

| Opção | Tempo | Facilidade | Link |
|-------|-------|-----------|------|
| **Netlify** | 2 min | ⭐⭐⭐⭐⭐ | `https://seu-site.netlify.app` |
| **Vercel** | 2 min | ⭐⭐⭐⭐⭐ | `https://seu-site.vercel.app` |
| **GitHub Pages** | 5 min | ⭐⭐⭐⭐ | `https://usuario.github.io` |

---

## 📱 TESTAR ANTES DE PUBLICAR

Se quiser testar o site localmente primeiro:

### Windows PowerShell (Servidor Local)
```powershell
# Navegue até a pasta do site
cd "c:\Users\PC\Downloads\site theo\site"

# Inicie servidor (Python - se tiver instalado)
python -m http.server 8000

# Abra no navegador: http://localhost:8000
```

### Com Live Server (VS Code)
1. Abra a pasta em VS Code
2. Instale extensão "Live Server"
3. Clique direito em `index.html` → "Open with Live Server"
4. Abre automaticamente no navegador

---

## ✨ RESULTADO FINAL

Depois de fazer o deploy, qualquer pessoa consegue:
- ✅ Acessar seu portfólio de fotografias
- ✅ Ver todas as galerias
- ✅ Abrir fotos em tela cheia
- ✅ Entrar em contato via WhatsApp/Email/Instagram
- ✅ Compartilhar seu site com clientes

---

## ❓ DÚVIDAS FREQUENTES

**P: Preciso deixar meu PC ligado?**
R: Não! Netlify/Vercel/GitHub hosteam o site nos servidores deles. Seu PC pode estar desligado.

**P: Quanto custa?**
R: Gratuito! Todos os serviços mencionados têm versão gratuita. Domínio personalizado custa ~R$40-100/ano.

**P: Posso editar depois?**
R: Sim! Você faz upload novamente e sobrescreve os arquivos.

**P: Minhas fotos ficam seguras?**
R: Sim! Implementamos todas as proteções de segurança (.htaccess, CSP headers, etc).

---

## 🚀 PRÓXIMAS AÇÕES

1. **Hoje**: Escolha Netlify ou Vercel e faça upload
2. **Semana que vem**: Registre domínio personalizado
3. **Após registrar**: Conecte domínio ao Netlify/Vercel
4. **Resultado**: `https://theohenriquefotografias.com` funcionando 24/7

---

## 📞 SUPORTE

Se tiver dúvidas:
- Netlify Support: https://support.netlify.com
- Vercel Docs: https://vercel.com/docs
- GitHub Pages: https://pages.github.com

---

**Status Final:** ✅ Site 100% pronto para deploy!
**Versão:** Produção 1.0
**Data de Atualização:** 5 de Dezembro de 2024
