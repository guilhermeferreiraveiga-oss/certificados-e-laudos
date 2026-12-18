# Sistema de Certificados e Laudos

Sistema para empresas de inspeção e calibração organizarem **relatórios de inspeção NR-13** e **certificados de calibração** e disponibilizarem esses documentos aos seus clientes, cada um com login e senha próprios e **com a marca da sua empresa**.

![Painel do cliente](imagens/painel-cliente.jpg)

## O que o sistema faz

- **Painel em cores:** equipamentos em dia (verde), a vencer (laranja) e vencidos (vermelho), com porcentagens.
- **Sua marca:** logotipo, razão social, CNPJ e endereço da sua empresa no topo, no login e nos relatórios.
- **Cada cliente vê só o que é dele:** login individual por indústria atendida.
- **Documentos no seu HD ou na nuvem:** o sistema guarda o link do PDF e abre o arquivo com um clique.
- **Rastreabilidade:** padrões usados em cada inspeção ou calibração, com o certificado e a validade de cada um.
- **Vencimentos:** lista de tudo que vence nos próximos meses, com exportação para Excel.
- **Relatório pronto para imprimir** ou salvar em PDF.

## Download

**[⬇ Baixar a versão mais recente](../../releases/latest)**

| Seu Windows | Arquivo |
| --- | --- |
| 64 bits | `Certificados-Laudos-Instalador-x.y.z-x64.exe` |
| 32 bits | `Certificados-Laudos-Instalador-x.y.z-x86.exe` |

Para saber se o seu Windows é de 32 ou 64 bits: botão direito em **Computador** (ou **Este Computador**) › **Propriedades** › "Tipo de sistema".

## Requisitos

- Windows 7 SP1, 8, 10 ou 11 (32 ou 64 bits)
- Google Chrome ou Microsoft Edge (no Windows 7, Chrome 109). O Internet Explorer não é compatível.
- Não precisa de senha de administrador do Windows nem de internet para usar na rede da empresa.

## Instalação

1. Baixe o instalador do seu Windows (x64 ou x86).
2. Dê dois cliques no arquivo. Se o Windows avisar que o editor é desconhecido, clique em **Executar** (ou **Mais informações › Executar assim mesmo**).
3. Avance até **Concluir**, com **Abrir o Certificados e Laudos agora** marcado.
4. Se o Windows perguntar sobre o firewall, clique em **Permitir acesso** (redes privadas).
5. No dia a dia, use o atalho **Certificados e Laudos** da área de trabalho. A janela minimizada na barra de tarefas é o motor do sistema: mantenha aberta enquanto usar.

## Primeiro acesso

1. Login: `admin` · Senha: `admin123`
2. Crie a sua senha (mínimo de 8 caracteres, com letras e números) e repita na confirmação.
3. Em **Configurações**, cadastre razão social, CNPJ, endereço, telefone, e-mail e o logotipo da sua empresa.

O passo a passo completo está no menu **Manual**, dentro do sistema.

![Tela de login com a marca da empresa](imagens/login.jpg)

## Dúvidas frequentes

- **Esqueci a senha do administrador:** menu Iniciar › Certificados e Laudos › **Redefinir senha do administrador**. A senha volta para `admin123` sem apagar dados.
- **Atualizar para uma versão nova:** rode o instalador novo por cima. Os dados são mantidos.
- **Backup:** copie a pasta `%LOCALAPPDATA%\Sistema Certificados e Laudos\dados` com o sistema fechado.
- **Acessar de outros computadores:** no computador do sistema, rode `ipconfig` e anote o IP; nos outros, abra `http://IP:3000` no Chrome.

---

Desenvolvido por **TechPress Engenharia**.
