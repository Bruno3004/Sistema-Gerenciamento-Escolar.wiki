
# Guia para Contribuir no Projeto `Sistema-Gerenciamento-Escolar`

## Pré-requisitos
---
Antes de começar, certifique-se de ter o seguinte instalado em sua máquina:

* **Git**
* **Docker**

## Passo a Passo para Contribuir
---

### 1. Faça um Fork do Repositório

1.  Acesse o **repositório original** do projeto `Sistema-Gerenciamento-Escolar` no GitHub.
    *https://github.com/Bruno3004/Sistema-Gerenciamento-Escolar.git*
2.  No canto superior direito da página do repositório, clique no botão "**Fork**".
3.  Escolha sua conta pessoal ou organização para onde deseja "forkar" o repositório.

    Isso criará uma cópia do repositório em sua própria conta do GitHub.

### 2. Clone o Repositório Forkado para sua Máquina Local

1.  No seu repositório "forkado" (na sua conta do GitHub), clique no botão verde "**Code**".
2.  Copie a URL **HTTPS** ou **SSH**.
3.  Abra seu terminal ou prompt de comando.
4.  Navegue até o diretório onde deseja clonar o projeto.
5.  Execute o seguinte comando, substituindo `[URL_DO_SEU_FORK]` pela URL que você copiou:

    ```bash
    git clone [URL_DO_SEU_FORK]
    ```

### 3. Crie uma Nova Branch

É uma boa prática criar uma nova branch para suas alterações, mantendo a branch `main` (ou `master`) limpa.

1.  Navegue para o diretório do projeto clonado:

    ```bash
    cd Sistema-Gerenciamento-Escolar
    ```

2.  Crie e mude para uma nova branch com um nome descritivo (ex: `feat/adicionar-nova-funcionalidade`, `fix/corrigir-bug-x`):

    ```bash
    git checkout -b nome-da-sua-branch
    ```

### 5. Faça suas Alterações

Agora é a hora de implementar suas contribuições!

* Corrija bugs.
* Adicione novas funcionalidades.
* Melhore a documentação.
* Refatore o código.

Certifique-se de **testar suas alterações localmente** para garantir que tudo funcione como esperado.

### 6. Faça o Commit de suas Alterações

Depois de fazer suas alterações, você precisará "commitar" (registrar) essas mudanças.

1.  Verifique o status dos seus arquivos para ver as modificações:

    ```bash
    git status
    ```

2.  Adicione os arquivos modificados para o "staging area":

    ```bash
    git add .
    ```

3.  Faça o commit das suas alterações com uma mensagem descritiva e concisa:

    ```bash
    git commit -m "Comentário Explicando o Que Foi Feito"
    ```

### 7. Envie suas Alterações para o seu Repositório Forkado

Envie suas alterações para a branch que você criou no seu repositório "forkado" no GitHub.

```bash
git push origin nome-da-sua-branch
```

### 8. Crie um Pull Request (PR)

Esta é a etapa final para submeter suas contribuições para o repositório original.

1.  Vá para o seu repositório "forkado" no GitHub.
2.  Você verá um botão ou uma mensagem indicando que sua branch tem commits que podem ser "puxados". Clique em "**Compare & pull request**".
3.  Revise a descrição do seu **Pull Request**. Forneça o máximo de detalhes possível sobre suas alterações:
    * O que foi feito?
    * Por que foi feito?
    * Como testar as alterações (se aplicável)?
    * Quaisquer problemas conhecidos.
4.  Clique em "**Create pull request**".

### 9. Revise e Colabore

Após criar o Pull Request, os mantenedores do projeto irão revisá-lo. Esteja pronto para:

* Responder a perguntas.
* Fazer alterações adicionais solicitadas.
* Discutir as melhores abordagens.

Se suas alterações forem aprovadas, elas serão mescladas (merged) na branch principal do projeto original!

---