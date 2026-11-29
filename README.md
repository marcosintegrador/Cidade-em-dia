# 🏙️ Cidade em Dia

Sabe aquele buraco na rua que ninguém resolve? Ou aquele poste apagado há semanas? O **Cidade em Dia** nasceu para ajudar a resolver esses problemas: uma plataforma em que o cidadão pode registrar ocorrências, a prefeitura acompanha os atendimentos e todos podem visualizar o andamento até a solução.

O projeto foi desenvolvido utilizando **Angular 22** e **Angular Material**.

## 🚀 Como executar o projeto

Certifique-se de ter o Node.js e o npm instalados.

```bash
cd Cidade-em-Dia
npm install
npm start
```

Depois, abra o navegador no endereço:

`http://localhost:4200`

A tela de login será exibida automaticamente.

## 🔑 Acesso ao sistema

O sistema possui três perfis de acesso, cada um com funcionalidades específicas:

- **Administrador:** gerencia usuários, categorias e ocorrências, além de visualizar o dashboard e as estatísticas.
- **Atendente:** acompanha as ocorrências registradas e atualiza seus status durante o atendimento.
- **Cidadão:** pode cadastrar ocorrências, acompanhar seus registros, apoiar ocorrências de outros moradores e visualizar os problemas no mapa.

### 🧪 Usuários e senhas para teste

Nesta versão de demonstração, **não há senhas pré-cadastradas**. A autenticação é simulada: o perfil de acesso é definido automaticamente pelo **e-mail informado** na tela de login, e o campo de senha é obrigatório no formulário, mas **qualquer valor é aceito** (ex.: `123456`).

| Perfil | E-mail para login | Senha |
|---|---|---|
| Administrador | `admin@exemplo.com` | qualquer (ex.: `123456`) |
| Atendente | `atendente@exemplo.com` | qualquer (ex.: `123456`) |
| Cidadão | `maria@exemplo.com` | qualquer (ex.: `123456`) |

**Regra de reconhecimento dos perfis:**

- E-mails que contenham a palavra `admin` acessam como **Administrador**.
- E-mails que contenham a palavra `atendente` acessam como **Atendente**.
- Qualquer outro e-mail acessa como **Cidadão**.

Se o e-mail informado ainda não existir na base local, um novo usuário é criado automaticamente com o perfil correspondente.

Também é possível criar uma conta pela opção de cadastro na tela de login. As novas contas são cadastradas com o perfil de **Cidadão**.

**Observação:** a autenticação utiliza uma implementação local demonstrativa. A validação efetiva de senhas ainda precisa ser concluída e as senhas não são armazenadas. Portanto, não utilize dados pessoais ou senhas reais durante os testes.
## 🏢 Funcionalidades por perfil

### 👤 Cidadão
- Cadastro de novas ocorrências.
- Consulta e acompanhamento das próprias ocorrências.
- Apoio às ocorrências de outros moradores.
- Visualização das ocorrências no mapa.

### 🛠️ Atendente
- Visualização das ocorrências disponíveis para atendimento.
- Atualização do status das ocorrências.
- Acompanhamento do andamento dos atendimentos.

### 👨‍💼 Administrador
- Dashboard com indicadores gerais.
- Consulta de estatísticas das ocorrências.
- Gerenciamento de ocorrências.
- Cadastro, edição e gerenciamento de usuários.
- Gerenciamento de categorias.

## 🗂️ Estrutura de dados

O sistema trabalha com quatro entidades principais:

- **Usuário:** representa os cidadãos, atendentes e administradores.
- **Categoria:** organiza e classifica os tipos de ocorrências.
- **Ocorrência:** armazena os problemas registrados pelos cidadãos.
- **Atendimento:** registra o histórico de alterações de status das ocorrências.

Os relacionamentos entre essas entidades estão representados no diagrama de classes, disponível em `docs/diagrama-classes.mmd`.

## 💾 Armazenamento de dados

Os dados são armazenados localmente no navegador por meio do `localStorage`. Dessa forma, as informações permanecem disponíveis no mesmo navegador e perfil de armazenamento, mesmo após atualizar a página.

**Importante:** como não há integração com banco de dados ou API nesta versão, os dados não são compartilhados automaticamente entre diferentes dispositivos ou navegadores.

## 👥 Integrantes do grupo

| Integrante | RA |
|---|---:|
| Kauan Ribeiro | 273006 |
| Otávio Siqueira Freire dos Santos | 273524 |
| Luiz Gustavo Legori Ramos | 273066 |
| Marcos Vinicius Gonçalves Miotto | 272975 |
| Pedro Henrique Cavalheiro Martins | 272747 |
| Gustavo Rodrigues Giamarco | 272805 |

---

**Cidade em Dia — Uma cidade melhor começa com a participação de todos!**
