# POC: Implementação de Content Security Policy (CSP)

Este projeto demonstra como utilizar o header **Content-Security-Policy** para mitigar ataques de injeção de código, como XSS (Cross-Site Scripting).

## 🛡️ O que é e por que é importante?

O **CSP** é uma camada de segurança adicional que ajuda a detectar e mitigar certos tipos de ataques, incluindo XSS e ataques de injeção de dados.

**O que ele defende:**
1.  **XSS (Cross-Site Scripting):** Impede que scripts maliciosos injetados por terceiros sejam executados no navegador do usuário.
2.  **Packet Sniffing:** Ao restringir de onde os dados podem ser carregados.
3.  **Clickjacking:** Pode ser usado para restringir quem pode "enquadrar" (iframe) seu site.

Sem o CSP, o navegador confia em qualquer código enviado pelo servidor. Com o CSP, o navegador obedece a uma "lista branca" de fontes confiáveis definida por você no Header HTTP.

---

## 🚀 Como Rodar a POC

Para começar a entender o CSP na prática, primeiro precisamos subir o ambiente e observar o comportamento padrão de bloqueio.

1. Certifique-se de ter o Docker instalado.
2. No terminal, dentro da pasta do projeto, execute:
   ```bash
   docker-compose up -d
   ```
3. Acesse no navegador: `http://localhost:8080`

---

## 🧪 Como Simular o Teste (Entendendo o Bloqueio)

Para validar que o CSP está funcionando e bloqueando ameaças, siga estes passos:

1. **Abra o Console do Desenvolvedor:** Pressione `F12` e vá na aba **Console**.
2. **Observe os Erros de Segurança:** Você verá mensagens de erro em vermelho indicando o bloqueio. Algo semelhante a:
   > *Refused to execute inline script because it violates the following Content Security Policy directive: "script-src 'self'".*
3. **Verifique os Headers:**
   - Vá na aba **Network (Rede)**.
   - Atualize a página (`F5`).
   - Clique na requisição do `localhost` (ou `index.html`).
   - Procure por `Content-Security-Policy` na seção **Response Headers**.

**O que aconteceu?**
- O script `<script>alert(...)</script>` dentro do HTML foi bloqueado porque nossa política atual não permite scripts escritos diretamente no HTML (`unsafe-inline`).
- O script externo do `evil-hacker.com` foi bloqueado porque o domínio não está na lista de fontes permitidas (apenas `'self'` está liberado).

---

## ⚖️ Scripts Inline: O Desafio do Hash

Por padrão, o CSP bloqueia scripts `inline` para evitar injeções. Mas e se você realmente precisar executar um script que está dentro do seu próprio HTML?

A melhor prática não é liberar tudo (usando `unsafe-inline`), mas sim usar o princípio do **Privilégio Mínimo**: liberar apenas aquele script específico usando uma assinatura digital (Hash SHA-256).

### Passo a passo para liberar um script específico:

**1. Descubra o Hash pelo próprio navegador (O jeito mais fácil):**
Como o CSP atual bloqueou o script, o navegador já calculou o hash dele para você. No erro do console que você viu na etapa anterior, procure por algo assim:
> *Either the 'unsafe-inline' keyword, a hash (**'sha256-abcde...'**), or a nonce...*

**2. Copie o Hash e atualize o Nginx:**
Copie esse valor exato (incluindo as aspas simples e o `sha256-`) e altere o seu `nginx.conf` adicionando-o à diretiva `script-src`:
```nginx
add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'sha256-SEU_HASH_AQUI=';" always;
```

**3. Reinicie e teste:**
Reinicie o container para aplicar a nova configuração:
```bash
docker-compose restart
```
Atualize a página. Note que agora o **alert** aparecerá, mas o console **ainda mostrará o erro de bloqueio** para o arquivo malicioso vindo de `evil-hacker.com`.

> ⚠️ **Atenção:** O hash é calculado sobre o conteúdo **exato** da tag `<script>`. Se você adicionar um espaço, pular uma linha ou alterar uma única letra no seu `index.html`, o hash mudará e o navegador voltará a bloquear o script. Você precisará pegar o novo hash no console e atualizar o Nginx novamente.

---

## 🛠️ Como Ajustar (Liberando Scripts Externos Confiáveis)

Se você precisar permitir um script de um domínio externo que você confia (como uma CDN, um gateway de pagamento ou o Google Analytics), basta adicioná-lo à lista de fontes confiáveis.

Altere o `nginx.conf` adicionando a URL desejada na diretiva `script-src`:
```nginx
add_header Content-Security-Policy "default-src 'self'; script-src 'self' [https://www.google-analytics.com](https://www.google-analytics.com);" always;
```