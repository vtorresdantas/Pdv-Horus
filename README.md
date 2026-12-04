<h1 align="center">👁️ Hórus PDV</h1>

<p align="center">
  Sistema web de Ponto de Venda para controle de vendas, estoque, clientes e relatórios.
</p>

<p align="center">
  <img alt="PHP" src="https://img.shields.io/badge/PHP-8-777BB4?style=for-the-badge&logo=php&logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-8-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
  <img alt="Bootstrap" src="https://img.shields.io/badge/Bootstrap-4-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white">
  <img alt="Power BI" src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black">
  <a href="LICENSE"><img alt="Licença MIT" src="https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge"></a>
</p>

![Painel inicial](screen/dashboard.png)

## Sumário

- [Sobre](#sobre)
- [Funcionalidades](#funcionalidades)
- [Perfis de acesso e regras de negócio](#perfis-de-acesso-e-regras-de-negócio)
- [Tecnologias](#tecnologias)
- [Arquitetura e estrutura de pastas](#arquitetura-e-estrutura-de-pastas)
- [Banco de dados](#banco-de-dados)
- [Instalação](#instalação)
- [Primeiro acesso](#primeiro-acesso)
- [Dashboard Power BI](#dashboard-power-bi)
- [Telas](#telas)
- [Limitações conhecidas e roadmap](#limitações-conhecidas-e-roadmap)
- [Créditos e licença](#créditos-e-licença)

## Sobre

O **Hórus PDV** é um sistema de gestão de vendas e produtos que facilita o controle de estoque, aumenta a produtividade e ajuda a controlar o acesso dos funcionários. Foi pensado para pequenos comércios que precisam sair de planilhas e cadernos com uma solução simples de instalar e de customizar.

Cadastre clientes, fornecedores e produtos, cadastre funcionários, registre vendas com baixa automática de estoque e gere relatórios.

## Funcionalidades

- **Autenticação:** login, cadastro de usuário com foto de perfil, edição de perfil e logout.
- **Clientes e fornecedores:** CRUD completo, máscaras de CPF, CNPJ, telefone e CEP, validação de CPF no navegador e preenchimento automático de endereço pela API [ViaCEP](https://viacep.com.br/).
- **Produtos:** código, nome, descrição, quantidade em estoque, preço unitário (custo), preço de venda, total e foto.
- **Venda (PDV):** escolha de cliente e produto, carrinho, desconto em porcentagem e pagamento em dinheiro, cartão de crédito ou cartão de débito.
- **Histórico de vendas:** consulta por número do pedido e reimpressão do pedido em PDF.
- **Relatórios:** clientes, fornecedores e produtos em Excel; vendas em PDF por ano ou para todos os anos.
- **Painel inicial:** gráficos em Google Charts (cadastros e vendas por ano).
- **Configurações (administrador):** senha master, permissões de usuários, recuperação de senha, exclusão de usuários e dados da empresa usados no cabeçalho do pedido.
- **Business Intelligence:** dashboard em Power BI na pasta [`Power BI`](Power%20BI).

## Perfis de acesso e regras de negócio

| Perfil | Valor em `perfil_usuario` | Acesso |
|---|---|---|
| Administrador | `1` | Tudo, incluindo o menu **Configurações** |
| Usuário | `2` (padrão no cadastro) | Cadastros, vendas, histórico e relatórios |

Regras principais:

1. **Cadastro de usuário:** CPF e nome de usuário precisam ser únicos. Todo novo usuário entra com perfil 2.
2. **Senha master:** exclusões de cliente, fornecedor e produto exigem a senha master, armazenada em `tb_configuracoes` e alterável pelo administrador.
3. **Venda:**
   - exige cliente, produto e quantidade maior que zero;
   - bloqueia quantidade acima do estoque disponível;
   - não permite o mesmo produto duas vezes no mesmo pedido;
   - o desconto é percentual e o sistema calcula o total com desconto;
   - pagamentos em cartão pedem o código da transação;
   - ao gravar, cada item vira uma linha em `tb_vendas` e o estoque do produto é reduzido.
4. **Pedido em PDF:** traz os dados da empresa (`tb_dados_empresariais`), o vendedor logado, os itens, o desconto, a forma de pagamento e a data e hora.
5. **Fotos:** produtos sem imagem usam `produto_sem_imagem.png`; usuários sem foto usam `logo.png`.

## Tecnologias

**Front-end:** [HTML](https://www.w3schools.com/html/), [CSS](https://www.w3schools.com/css/), [Bootstrap](https://getbootstrap.com/), [JavaScript](https://www.javascript.com/), [jQuery](https://jquery.com/download/) (com jQuery Mask), [SweetAlert2](https://sweetalert2.github.io/), [Google Charts](https://developers.google.com/chart), Font Awesome.

**Back-end:** [PHP](https://www.php.net/) com PDO, [mPDF](https://mpdf.github.io/) (instalado via Composer) e sessões PHP.

**Dados e integrações:** [MySQL](https://www.mysql.com/) e [ViaCEP](https://viacep.com.br/).

## Arquitetura e estrutura de pastas

Aplicação em PHP orientado a objetos, organizada em camadas **Model → Service → Controller**. As páginas ficam em `pdv_public/` e a lógica de negócio em `pdv/`.

```text
Pdv-Horus/
├── Power BI/          # Dashboard .pbix, imagens e conector MySQL
├── diagrama_bd/
│   └── pdv_horus.sql  # Script de criação do banco e das tabelas
├── pdv/               # Back-end
│   ├── conexao.php            # Conexão PDO com o MySQL
│   ├── *_model.php            # Entidades
│   ├── *_service.php          # Acesso a dados (SQL)
│   └── *_controller.php       # Regras e fluxo das requisições
├── pdv_public/        # Front-end acessado pelo navegador
│   ├── *.php                  # Páginas (login, venda, cadastros, relatórios...)
│   ├── js/  css/  img/        # Scripts, estilos e imagens
│   └── plugins/               # composer.json (mPDF)
├── screen/            # Capturas de tela
├── LICENSE
└── README.md
```

## Banco de dados

Banco `pdv_horus` (MySQL 8, InnoDB, `utf8mb4`) com sete tabelas:

| Tabela | Finalidade |
|---|---|
| `tb_usuarios` | Usuários, credenciais, foto e perfil |
| `tb_clientes` | Cadastro de clientes |
| `tb_fornecedores` | Cadastro de fornecedores |
| `tb_produtos` | Produtos, estoque, preço de custo e de venda |
| `tb_vendas` | Itens vendidos (uma linha por item, com o número do pedido) |
| `tb_configuracoes` | Senha master |
| `tb_dados_empresariais` | Dados da empresa para o cabeçalho do pedido |

> Os valores monetários são gravados como texto no formato brasileiro (por exemplo `1.234,56`). Ao consumir os dados em BI ou em outros sistemas, converta para número.

## Instalação

### Requisitos

- PHP 8 ou superior
- MySQL 8 (ou MariaDB compatível)
- Apache (recomendado: [XAMPP](https://www.apachefriends.org/pt_br/download.html))
- [Composer](https://getcomposer.org/) (para o mPDF)

### Passo a passo

1. **Obtenha o projeto**

   ```bash
   git clone https://github.com/vtorresdantas/Pdv-Horus.git
   ```

   Copie a pasta para o diretório do servidor (no XAMPP, `htdocs`).

2. **Inicie o Apache e o MySQL** pelo painel do XAMPP.

3. **Crie o banco:** abra o phpMyAdmin em `http://localhost/phpmyadmin/` e execute o arquivo `diagrama_bd/pdv_horus.sql`.

4. **Configure a conexão** em `pdv/conexao.php`:

   ```php
   private $host   = 'localhost';
   private $dbname = 'pdv_horus';
   private $user   = 'root';
   private $pass   = '';
   ```

5. **Instale o mPDF** (necessário para os PDFs), caso a pasta `pdv_public/plugins/vendor` não exista:

   ```bash
   cd pdv_public/plugins
   php composer.phar install
   ```

6. **Acesse a aplicação:** `http://localhost/<nome-da-pasta>/pdv_public/`

### Permissões de pasta

O PHP precisa de permissão de escrita em `pdv/img/produtos/` e `pdv/img/usuarios/` para salvar as fotos.

## Primeiro acesso

O script SQL cria apenas a estrutura, sem usuário nem senha master. Crie-os uma vez pelo phpMyAdmin (aba SQL):

```sql
USE pdv_horus;

-- Senha master (troque 'master123' por uma senha sua)
INSERT INTO tb_configuracoes (senha_master_configuracoes) VALUES (MD5('master123'));

-- Usuário administrador (troque os dados e a senha)
INSERT INTO tb_usuarios
  (cpf_usuario, nome_usuario, username_usuario, password_usuario, email_usuario, perfil_usuario)
VALUES
  ('000.000.000-00', 'Administrador', 'admin', MD5('admin123'), 'admin@exemplo.com', '1');
```

Depois faça login com `admin` e altere a senha pelo perfil. Os demais usuários podem se cadastrar pela tela **Registrar** e receber permissões na área de Configurações.

> ⚠️ Use senhas fortes. Não publique o sistema em produção com as credenciais de exemplo (veja a seção de limitações).

## Dashboard Power BI

A pasta [`Power BI`](Power%20BI) contém o dashboard do projeto (`Dashboard - PDV HORUS.pbix`) e o conector MySQL (`mysql-connector-net-8.2.0.msi`).

Para conectar ao seu banco: instale o conector, abra o `.pbix` no Power BI Desktop e, em **Transformar dados > Configurações da fonte de dados**, aponte para o seu servidor MySQL e para o banco `pdv_horus`.

Como valores e totais são gravados como texto, o ideal é consumir views SQL que convertem os dados para número e evitam somar o total do pedido mais de uma vez. Um pacote com views, medidas DAX (dia, mês, trimestre, semestre e ano, margem, curva ABC, ruptura e cobertura de estoque) e um guia de páginas pode ser adicionado à pasta `Power BI`.

## Telas

| Login | Registrar |
|---|---|
| ![Login](screen/login.png) | ![Registrar](screen/registrar.png) |

| Venda | Histórico de vendas |
|---|---|
| ![Venda](screen/tela_venda.png) | ![Histórico](screen/historico_vendas.png) |

| Cadastros | Relatórios |
|---|---|
| ![Cadastros](screen/menu_cadastros.png) | ![Relatórios](screen/menu_relatorios.png) |

| Pedido em PDF | Configurações |
|---|---|
| ![Impressão](screen/impressao_venda.png) | ![Configurações](screen/configuracoes.png) |

## Limitações conhecidas e roadmap

O projeto é uma base didática e funcional para pequenos comércios. Antes de uso em produção, recomenda-se tratar os pontos abaixo.

**Segurança**
- [ ] Trocar MD5 por `password_hash()` / `password_verify()`
- [ ] Exigir sessão e perfil em todos os controllers (hoje a proteção está nas páginas, não em todas as ações do back-end)
- [ ] Enviar a senha master por POST, não pela URL, nas exclusões
- [ ] Proteção contra CSRF e escape de saída (`htmlspecialchars`) nos relatórios e telas
- [ ] Validar uploads pelo conteúdo real do arquivo, não pelo tipo informado pelo navegador
- [ ] Usar usuário de banco dedicado, com senha, em vez de `root`

**Integridade dos dados**
- [ ] Fechamento de venda dentro de uma transação
- [ ] Valores monetários em `DECIMAL` em vez de texto
- [ ] Chave estrangeira entre venda e produto
- [ ] Número de pedido sequencial por pedido, e não por linha

**Funcionalidades**
- [ ] Controle de caixa, cancelamento e devolução de vendas
- [ ] Entrada de estoque, estoque mínimo e alertas
- [ ] Log de auditoria
- [ ] Emissão fiscal (NFC-e), Pix e leitor de código de barras

Contribuições são bem-vindas: abra uma *issue* ou envie um *pull request*.

## Créditos e licença

- Projeto original: **Hórus PDV**, de [Flávio Oliveira](https://github.com/oliveiradeflavio/horus_pdv).
- Esta versão: adaptada por [Vitor Torres Dantas](https://github.com/vtorresdantas).

Distribuído sob a licença **MIT**. Consulte o arquivo [LICENSE](LICENSE).
