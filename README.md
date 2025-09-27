# ⚙️ Gerenciar Processos

<p align="left">
    <img src="./Arquivos/logo.jpg" alt="Logo" width="75%">
</p>


**Autor:**  *João Victor Moura*

**Curso:**  *Cloud Computing AWS*

> Este documento é um guia prático e rápido voltado para iniciantes que estão começando a explorar o Amazon Linux, com foco nas operações básicas de gerenciamento de processos.

---


## 📌 Objetivos

- Crie um novo arquivo de log para listagens de processos
- Use o comando top
- Estabeleça uma tarefa repetitiva que execute seus comandos de auditoria anteriores uma vez por dia

## 💡 Dicas Úteis 

### Usar o comando ```pwd``` para validar se está no diretório correto. 
### Usar o comando ```ls``` para conferir se criou os arquivos corretamente.

## 📝 Passo 1: Criar Lista de Processos

### 1.1 - Se você não estiver nesta pasta **/home/ec2-user/companyA**, digite o seguinte comando no terminal e pressione Enter. ```cd companyA```
### 1.2 - Visualize todos os processos em execução na máquina e filtre a palavra root, digite o seguinte comando no terminal e pressione Enter. ```sudo ps -aux | grep -v root | sudo tee SharedFolders/processes.csv```
### 1.3 - Valide seu trabalho digitando ```cat SharedFolders/processes.csv``` e pressione Enter.


<p align="left">
    <img src="./Arquivos/Screenshot_1.jpg" alt="1" width="80%">
</p>


## 📝 Passo 2: Listar os processos usando o comando **top**

### 2.1 - No terminal principal, execute o comando ``top`` e pressione Enter.
### 2.2 - Para sair do **top**, pressione ``q`` e pressione Enter.
### 2.3 - Você também pode executar o top com as seguintes opções para encontrar informações de uso e versão, digite o seguinte comando no terminal e pressione Enter. ```top -hv```


<p align="left">
    <img src="./Arquivos/Screenshot_2.jpg" alt="2" width="80%">
</p>

<p align="left">
    <img src="./Arquivos/Screenshot_3.jpg" alt="3" width="80%">
</p>


## 📝 Passo 3: Criar uma tarefa Cron

### 3.1 - Para criar uma tarefa cron que cria o arquivo de auditoria com **#####** para cobrir todos os arquivos **.csv**, digite o seguinte comando no terminal e pressione Enter. ```sudo crontab -e```
### 3.2 - Pressione ``i`` para entrar no modo de inserção e pressione Enter.
### 3.3 - Para a primeira linha, digite ```SHELL=/bin/bash``` pressione a barra de espaço.
### 3.4 - Para a segunda linha, digite ```PATH=/usr/bin:/bin:/usr/local/bin``` e pressione Enter.
### 3.5 - Para a terceira linha, digite ```MAILTO=root``` e pressione Enter.
### 3.6 - Para a última linha, digite ```0 * * * * ls -la $(find .) | sed -e 's/..csv/#####.csv/g' > /home/ec2-user/companyA/SharedFolders/filteredAudit.csv```
### 3.7 - Para salvar e fechar o arquivo, pressione ESC. Depois, pressione Enter, digite ```:wq``` e Enter.
### 3.8 - Para validar seu trabalho, digite ```sudo crontab -l```


<p align="left">
    <img src="./Arquivos/Screenshot_4.jpg" alt="4" width="80%">
</p>

<p align="left">
    <img src="./Arquivos/Screenshot_5.jpg" alt="5" width="80%">
</p>