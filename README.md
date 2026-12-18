# Classificar 865

Classifica a **consulta 865 do Sistema MA** (Revenda e Insumos) pelas Regras Fiscais de PIS/COFINS e monta as tabelas dinâmicas de análise de crédito, com um clique.

**[⬇️ Baixar o Classificar865.exe](https://github.com/dihpinatti-collab/classificar-865/releases/latest/download/Classificar865.exe)**

---

## O que você recebe

Uma cópia da sua 865, **com a classificação de cada item** e seis abas de análise prontas:

| Aba | O que mostra |
|---|---|
| **1. Revenda** | Bens comprados para revenda que não geraram crédito |
| **2. Insumos** | Bens e serviços usados como insumo, sem crédito |
| **3. Devolução** | Devoluções de venda sem crédito |
| **4. Compra SN** | Itens de alíquota zero (regra 73) comprados de fornecedor do Simples Nacional |
| **5. Reporto** | Itens de alíquota zero (regra 73) comprados de fornecedor fora do Simples Nacional |
| **6. Bebidas Frias** | Águas, refrigerantes, cervejas e similares (Lei 13.097/2015, art. 14) |

> As abas 4, 5 e 6 são recortes das abas 1 e 2. **Não some** essas abas com as demais.

Sua planilha original **não é alterada**.

---

## Antes de começar

- ✅ Windows 10 ou 11
- ✅ Microsoft Excel instalado no computador (o Excel online não serve)
- ✅ Internet na **primeira vez** que abrir o programa

Não é preciso instalar mais nada.

---

## Instalação (uma vez só)

1. **Baixe** o programa pelo link no topo da página.
2. **Abra** o arquivo baixado com dois cliques (ele fica na pasta `Downloads`). Na primeira vez, o Windows pode mostrar o aviso *"O Windows protegeu o computador"*:
   - clique em **Mais informações**;
   - depois em **Executar assim mesmo**.
3. O programa **se instala sozinho** e avisa **Instalado**. Em seguida abre a janela do programa, já pronta para usar.

Pronto: aparece o atalho **Classificar 865** na Área de Trabalho e no Menu Iniciar. Daqui em diante, **use sempre o atalho**. O arquivo baixado pode ir para a lixeira.

---

## Como usar

1. No Sistema MA, **exporte a consulta 865** em Excel, do jeito de sempre.
2. **Feche** essa planilha no Excel, se ela estiver aberta.
3. **Arraste** a planilha 865 para cima do atalho **Classificar 865** na Área de Trabalho.
   *Ou abra o atalho (Área de Trabalho ou Menu Iniciar), clique em **Escolher planilha…** e depois em **Classificar**.*
4. **Aguarde.** A janela mostra as 4 etapas e o tempo. A última pode levar até 10 minutos: **não feche a janela**.
5. Quando aparecer **Pronto!**, clique em **Abrir resultado** (ou **Abrir pasta**). Para outra planilha, **Classificar outra**.

Se der erro, a janela diz o que houve e o que fazer; o botão **Abrir log** mostra o detalhe para o suporte.

O resultado fica **na mesma pasta da planilha original**, com o nome:

```
<nome da sua planilha> - classificada.xlsx
```

---

## Atualizações

Você não precisa fazer nada. Toda vez que abre, o programa confere se há versão nova dele ou da tabela de regras e atualiza sozinho. Toda atualização é **assinada digitalmente**: o programa recusa qualquer arquivo que não venha de nós.

Sem internet, ele funciona normalmente com a última versão baixada e avisa em uma linha.

---

## Desinstalar

Em **Configurações → Aplicativos → Aplicativos instalados**, procure **Classificar 865** e clique em **Desinstalar**. Confirme com **S** na janela que aparecer. Saem o programa, os atalhos e a tabela de regras. Ficam só os arquivos de log, para o suporte, em `%LOCALAPPDATA%\Classificar865\logs`. Suas planilhas não são tocadas.

---

## Problemas comuns

| O que aparece | O que fazer |
|---|---|
| *"O Windows protegeu o computador"* | Clique em **Mais informações** e depois em **Executar assim mesmo**. |
| *"Não achei a Master… Na primeira vez o programa precisa de internet"* | Conecte o computador à internet e abra o programa de novo. |
| *"Excel de mesa não encontrado"* e o resultado saiu **sem as abas de análise** | Instale o Microsoft Excel e rode de novo. |
| *"A planilha não parece a consulta 865 do MA"* | Confira se exportou a **consulta 865** do Sistema MA, e não outra. |
| *"Não consegui gravar… está aberto no Excel?"* | Feche no Excel o arquivo `- classificada.xlsx` e rode de novo. |
| O antivírus bloqueou o programa | Peça à sua equipe de TI para liberar o `Classificar865.exe` (fica em `%LOCALAPPDATA%\Programs\Classificar865`). |
| Algum item ficou **sem regra** | É um NCM que a tabela de regras ainda não cobre. Confira esse item pela descrição. |

---

## Privacidade

Tudo roda **no seu computador**. Nenhuma planilha sua é enviada para a internet: o programa só **baixa** as atualizações.

---

<sub>Programa criado por Diego Pinatti e colaboradores.</sub>
