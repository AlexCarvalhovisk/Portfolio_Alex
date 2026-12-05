# 🚀 Portfólio — Alex Carvalho

Portfólio profissional desenvolvido para apresentar minha trajetória, conhecimentos técnicos, projetos e experiência como **Desenvolvedor de Software**, com foco em **desenvolvimento backend, Java, Spring Boot, APIs REST, integração de sistemas e aplicações corporativas**.

O projeto também demonstra conhecimentos em desenvolvimento frontend utilizando **Angular, TypeScript, HTML5 e CSS3**, além da integração com serviços externos.

---

## 🌐 Sobre o projeto

Este projeto foi desenvolvido como meu **portfólio profissional**, com o objetivo de centralizar informações sobre minha experiência, especialidades, tecnologias, projetos e formas de contato.

Além de funcionar como uma apresentação profissional, o projeto também serve como demonstração prática dos meus conhecimentos em desenvolvimento de aplicações web.

### Principais funcionalidades

* 📱 Layout responsivo para desktop, tablet e dispositivos móveis
* 🧭 Navegação por seções através de menu responsivo
* 📄 Download do currículo em PDF
* 📧 Formulário de contato integrado ao EmailJS
* 💼 Apresentação de especialidades técnicas
* 🛠️ Exibição das principais tecnologias utilizadas
* 🚀 Apresentação de projetos desenvolvidos
* 🔗 Integração com GitHub e LinkedIn
* 💬 Acesso direto ao WhatsApp
* ♿ Recursos básicos de acessibilidade
* 🎨 Interface personalizada com identidade visual própria

---

## 🧰 Tecnologias utilizadas

### Frontend

* **Angular**
* **TypeScript**
* **HTML5**
* **CSS3**

### Interface e componentes

* **Bootstrap**
* **Bootstrap Icons**

### Integrações

* **EmailJS** — envio das mensagens do formulário de contato diretamente pelo frontend.

### Controle de versão

* **Git**
* **GitHub**

---

## 🏗️ Estrutura do projeto

A aplicação foi organizada utilizando a estrutura de componentes do Angular:

```text
portfolio_alex/
│
├── src/
│   ├── app/
│   │   └── site-alex/
│   │       ├── site-alex.component.ts
│   │       ├── site-alex.component.html
│   │       └── site-alex.component.css
│   │
│   ├── assets/
│   │   ├── pdf/
│   │   ├── imagens/
│   │   └── ...
│   │
│   ├── index.html
│   ├── main.ts
│   └── styles.css
│
├── angular.json
├── package.json
├── tsconfig.json
└── README.md
```

---

## 🅰️ Angular

O projeto utiliza uma arquitetura baseada em componentes do Angular.

Entre os recursos utilizados estão:

* Componentes standalone
* Data binding
* Event binding
* Property binding
* Template-driven forms
* Validação de formulário
* Controle de estado da interface
* Sintaxe de controle de fluxo do Angular
* Integração com bibliotecas externas

Um exemplo de controle do menu mobile é realizado através do estado do componente:

```typescript
menuAberto = false;

abrirMenu(): void {
  this.menuAberto = true;
}

fecharMenu(): void {
  this.menuAberto = false;
}
```

O template utiliza o estado para controlar a abertura e fechamento do menu:

```html
<div
  class="menu-mobile"
  [class.abrir-menu]="menuAberto"
>
```

---

## 📧 Formulário de contato

O formulário utiliza o recurso de **Template-driven Forms** do Angular para validação dos campos.

São realizadas validações como:

* Nome obrigatório
* E-mail válido
* Assunto obrigatório
* Mensagem obrigatória
* Quantidade mínima de caracteres
* Estado de envio
* Mensagens de sucesso e erro

O envio das informações é realizado através do **EmailJS**, permitindo que o formulário envie mensagens sem a necessidade de um backend próprio exclusivamente para essa funcionalidade.

---

## 📱 Responsividade

O layout foi desenvolvido considerando diferentes tamanhos de tela:

```text
Desktop
   ↓
Tablet
   ↓
Smartphone
```

Foram utilizados **CSS Media Queries** para adaptar:

* Menu de navegação
* Menu mobile
* Hero
* Cards
* Formulário
* Imagens
* Rodapé
* Links sociais
* Botão do WhatsApp

No desktop e tablet, o WhatsApp permanece como botão de acesso rápido.

Em dispositivos móveis, o contato pelo WhatsApp é apresentado junto aos demais links do rodapé, evitando que o botão fique sobrepondo o conteúdo da página.

---

## 🎨 Identidade visual

O projeto utiliza uma identidade visual própria baseada principalmente em:

* Fundo escuro
* Destaques em `darkorange`
* Tipografia clara
* Cards com bordas e efeitos de destaque
* Animações sutis
* Elementos com bordas arredondadas

A proposta visual foi pensada para transmitir uma identidade tecnológica sem comprometer a legibilidade e a navegação.

---

## 📂 Projetos apresentados

O portfólio apresenta projetos relacionados ao desenvolvimento de APIs e aplicações backend, incluindo:

### API de Previsão do Tempo

Projeto desenvolvido para consulta e processamento de informações meteorológicas.

**Tecnologias/conceitos:**

* Java
* API REST
* Backend

### API de Cartão de Visitas

API desenvolvida para gerenciamento de informações de cartões de visita digitais.

**Tecnologias/conceitos:**

* Java
* API REST
* Backend

### API de Votação Eletrônica

API desenvolvida para gerenciamento de processos de votação eletrônica.

**Tecnologias/conceitos:**

* Java
* API REST
* Backend

---

## ▶️ Como executar o projeto

### Pré-requisitos

Antes de executar a aplicação, é necessário possuir instalado:

* Node.js
* npm
* Angular CLI

### Instalação

Clone o repositório:

```bash
git clone https://github.com/AlexCarvalhovisk/portfolio_alex.git
```

Entre na pasta:

```bash
cd portfolio_alex
```

Instale as dependências:

```bash
npm install
```

Caso o Bootstrap Icons ainda não esteja instalado:

```bash
npm install bootstrap-icons
```

Execute a aplicação:

```bash
npm start
```

A aplicação estará disponível localmente através do servidor de desenvolvimento do Angular.

---

## ⚙️ Configuração do EmailJS

Para utilizar o formulário de contato, é necessário configurar uma conta no EmailJS e informar no componente Angular:

```typescript
private readonly emailJsServiceId = 'SEU_SERVICE_ID';
private readonly emailJsTemplateId = 'SEU_TEMPLATE_ID';
private readonly emailJsPublicKey = 'SUA_PUBLIC_KEY';
```

Essas informações são utilizadas para realizar o envio do formulário através do EmailJS.

> **Importante:** chaves privadas ou credenciais sensíveis não devem ser armazenadas no código-fonte ou publicadas no GitHub.

---

## 📈 Objetivo profissional

Este projeto faz parte da minha trajetória de evolução como desenvolvedor e representa minha busca contínua por aprimoramento técnico.

Atualmente, tenho direcionado meus estudos e projetos principalmente para:

```text
Java
   ↓
Spring Boot
   ↓
APIs REST
   ↓
Integração de sistemas
   ↓
Banco de dados
   ↓
Arquitetura e boas práticas
```

Também mantenho conhecimentos em frontend, testes, automação, bancos de dados, infraestrutura e ferramentas modernas de desenvolvimento.

---

## 👨‍💻 Sobre mim

Sou **Alex Carvalho**, graduado em **Análise e Desenvolvimento de Sistemas pelo Instituto Federal do Rio Grande do Sul (IFRS)**.

Minha principal atuação está voltada ao desenvolvimento backend com **Java e Spring Boot**, com foco na construção de APIs REST, implementação de regras de negócio, integração entre sistemas e desenvolvimento de soluções para ambientes corporativos.

Busco escrever código organizado, escalável e de fácil manutenção, utilizando boas práticas de desenvolvimento e ferramentas modernas para aumentar a produtividade e a qualidade das entregas.

---

## 📫 Contato

**LinkedIn:**
https://www.linkedin.com/in/alexcarvalhovisk/

**GitHub:**
https://github.com/AlexCarvalhovisk

**E-mail:**
[alexcarvalhovisk@gmail.com](mailto:alexcarvalhovisk@gmail.com)

---

## ⭐ Considerações

Este projeto está em constante evolução e poderá receber novas funcionalidades, melhorias de interface, otimizações de performance e novos projetos ao longo da minha jornada profissional.

**Obrigado pela visita!**

---

### Desenvolvido por Alex Carvalho

💻 Desenvolvedor de Software
☕ Java | Spring Boot
🌐 Angular | TypeScript
🗄️ SQL | PostgreSQL
🔗 APIs REST | Integrações
🚀 Git | GitHub | Docker
