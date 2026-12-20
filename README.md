<div align="center">

# 🐧 Linux para Iniciantes

### Guia visual e prático: do terminal às permissões, com foco em quem quer entrar em tecnologia e segurança

![Nível](https://img.shields.io/badge/n%C3%ADvel-iniciante-brightgreen?style=for-the-badge)
![Tema](https://img.shields.io/badge/tema-linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Idioma](https://img.shields.io/badge/idioma-PT--BR-yellow?style=for-the-badge)
![Contribui%C3%A7%C3%B5es](https://img.shields.io/badge/contribui%C3%A7%C3%B5es-bem--vindas-ff69b4?style=for-the-badge)

</div>

---

### 📑 Sumário

1. [O que é Linux?](#-o-que-é-linux)
2. [Distribuições](#-distribuições)
3. [Estrutura de diretórios](#-estrutura-de-diretórios)
4. [Terminal e shell](#-terminal-e-shell)
5. [Comandos essenciais](#-comandos-essenciais)
6. [Pipes e redirecionamento](#-pipes-e-redirecionamento)
7. [Permissões](#-permissões)
8. [Usuários e grupos](#-usuários-e-grupos)
9. [Processos](#-processos)
10. [Gerenciamento de pacotes](#-gerenciamento-de-pacotes)
11. [Rede no Linux](#-rede-no-linux)
12. [Introdução ao Bash script](#-introdução-ao-bash-script)
13. [Linux e segurança](#-linux-e-segurança)
14. [Cheat sheet](#-cheat-sheet)
15. [Para continuar estudando](#-para-continuar-estudando)

---

### 🧠 O que é Linux?

**Linux** é, tecnicamente, o **kernel** (o núcleo) de um sistema operacional. Ele faz a ponte entre o hardware (processador, memória, disco, rede) e os programas. Quando falamos "Linux" no dia a dia, geralmente nos referimos a uma **distribuição**: o kernel somado a ferramentas, interface e gerenciador de pacotes.

```mermaid
graph TD
    U["👩‍💻 Você / Aplicativos"] --> S["💬 Shell e programas<br/>bash, ls, firefox..."]
    S --> K["🧬 Kernel Linux<br/>processos, memória, drivers, arquivos"]
    K --> H["🖥 Hardware<br/>CPU, RAM, disco, rede"]
```

**Por que aprender Linux?**

| Motivo | Detalhe |
|---|---|
| 🌍 Está em todo lugar | Servidores, nuvem, Android, roteadores, supercomputadores |
| 🔐 Padrão em segurança | Ferramentas de pentest e análise rodam em Linux (Kali, Parrot) |
| 🆓 Livre e gratuito | Código aberto, você pode estudar e modificar |
| ⚙ Controle total | Quase tudo se faz (e se automatiza) pelo terminal |

---

### 🧾 Distribuições

| Distribuição | Para quem | Gerenciador de pacotes |
|---|---|---|
| **Ubuntu** | Iniciantes, uso geral e servidores | `apt` |
| **Debian** | Estabilidade, servidores | `apt` |
| **Linux Mint** | Quem vem do Windows | `apt` |
| **Fedora** | Tecnologias novas, desenvolvedores | `dnf` |
| **Arch Linux** | Quem quer montar tudo do zero | `pacman` |
| **Kali Linux** | Testes de segurança autorizados | `apt` |

> 💡 **Dica:** para começar, instale o **Ubuntu** ou o **Linux Mint** em uma máquina virtual (VirtualBox). Assim você pode errar sem riscos.

---

### 📂 Estrutura de diretórios

No Linux **tudo parte da raiz `/`**. Não existem letras de unidade como `C:`.

```mermaid
graph TD
    R["/ (raiz)"] --> bin["/bin<br/>comandos básicos"]
    R --> etc["/etc<br/>configurações"]
    R --> home["/home<br/>pastas dos usuários"]
    R --> var["/var<br/>logs e dados variáveis"]
    R --> tmp["/tmp<br/>arquivos temporários"]
    R --> usr["/usr<br/>programas instalados"]
    R --> root["/root<br/>home do administrador"]
    R --> dev["/dev<br/>dispositivos"]
    R --> proc["/proc<br/>informações do sistema"]
```

| Diretório | O que guarda |
|---|---|
| `/` | Raiz de todo o sistema |
| `/home/seu-usuario` | Seus arquivos pessoais (`~` é atalho para ele) |
| `/etc` | Arquivos de configuração do sistema |
| `/var/log` | Logs: onde investigar o que aconteceu |
| `/bin`, `/usr/bin` | Programas e comandos executáveis |
| `/tmp` | Arquivos temporários (limpos ao reiniciar) |
| `/dev` | Dispositivos representados como arquivos |
| `/proc` | Informações em tempo real sobre processos e kernel |
| `/root` | Pasta pessoal do superusuário (root) |

> No Linux, **"tudo é um arquivo"**: documentos, pastas, dispositivos e até conexões de rede são tratados como arquivos.

---

### 💻 Terminal e shell

O **terminal** é a janela onde você digita comandos. O **shell** (geralmente o **Bash**) é o programa que interpreta esses comandos.

**Anatomia do prompt:**

```
bianca@ubuntu:~/projetos$ ls -l /etc
│      │      │         │ │  │  └── argumento (o alvo do comando)
│      │      │         │ │  └───── opção (flag) que muda o comportamento
│      │      │         │ └──────── comando
│      │      │         └────────── $ = usuário comum  (# = root)
│      │      └──────────────────── diretório atual (~ = sua home)
│      └─────────────────────────── nome da máquina
└────────────────────────────────── usuário
```

**Atalhos que poupam tempo:**

| Atalho | O que faz |
|---|---|
| `Tab` | Completa nomes de arquivos e comandos |
| `↑` / `↓` | Navega pelo histórico de comandos |
| `Ctrl + C` | Interrompe o comando em execução |
| `Ctrl + L` | Limpa a tela |
| `Ctrl + R` | Busca no histórico |
| `Ctrl + A` / `Ctrl + E` | Vai para o início / fim da linha |

**Ajuda embutida:**

```bash
man ls          # manual completo do comando
ls --help       # resumo rápido
whatis ls       # descrição em uma linha
```

---

### 🔧 Comandos essenciais

#### Navegação

| Comando | Função |
|---|---|
| `pwd` | Mostra o diretório atual |
| `ls` | Lista arquivos (`ls -la` mostra detalhes e ocultos) |
| `cd pasta` | Entra em uma pasta |
| `cd ..` | Sobe um nível |
| `cd ~` ou `cd` | Vai para a sua home |
| `cd -` | Volta ao diretório anterior |

#### Arquivos e pastas

| Comando | Função |
|---|---|
| `mkdir pasta` | Cria uma pasta (`-p` cria subpastas de uma vez) |
| `touch arquivo.txt` | Cria um arquivo vazio |
| `cp origem destino` | Copia (`-r` para pastas) |
| `mv origem destino` | Move ou renomeia |
| `rm arquivo` | Apaga (`-r` para pastas, **não tem lixeira**) |
| `rmdir pasta` | Apaga pasta vazia |

> ⚠️ **Cuidado com o `rm -rf`:** ele apaga sem perguntar e sem volta. Confira o caminho antes de dar Enter.

#### Ver o conteúdo de arquivos

| Comando | Função |
|---|---|
| `cat arquivo` | Mostra o arquivo inteiro |
| `less arquivo` | Lê com rolagem (`q` para sair) |
| `head -n 10 arquivo` | Mostra as 10 primeiras linhas |
| `tail -n 10 arquivo` | Mostra as 10 últimas linhas |
| `tail -f arquivo` | Acompanha o arquivo em tempo real (ótimo para logs) |
| `wc -l arquivo` | Conta as linhas |

#### Buscar

| Comando | Função |
|---|---|
| `find / -name "arquivo.txt"` | Procura arquivos pelo nome |
| `grep "texto" arquivo` | Procura um texto dentro de arquivos |
| `grep -r "texto" pasta/` | Procura em todas as pastas |
| `grep -i "texto" arquivo` | Ignora maiúsculas e minúsculas |
| `which comando` | Mostra onde um comando está instalado |

#### Informações do sistema

| Comando | Função |
|---|---|
| `whoami` | Seu usuário atual |
| `uname -a` | Dados do kernel e do sistema |
| `df -h` | Espaço em disco |
| `free -h` | Uso de memória |
| `uptime` | Há quanto tempo o sistema está ligado |
| `date` | Data e hora |

---

### 🔁 Pipes e redirecionamento

O Linux brilha quando você **encadeia comandos pequenos** para resolver problemas grandes.

```mermaid
graph LR
    A["📄 Arquivo ou comando"] -- "stdout" --> P{"| pipe"}
    P --> B["🔎 grep / sort / wc"]
    B -- "> redireciona" --> F["📝 resultado.txt"]
```

| Símbolo | Significado | Exemplo |
|:---:|---|---|
| `\|` | Envia a saída de um comando para o próximo | `ls -l \| grep ".txt"` |
| `>` | Grava a saída em um arquivo (sobrescreve) | `ls > lista.txt` |
| `>>` | Grava no final do arquivo (acrescenta) | `date >> registro.txt` |
| `<` | Usa um arquivo como entrada | `sort < nomes.txt` |
| `2>` | Redireciona só as mensagens de erro | `comando 2> erros.txt` |
| `&&` | Executa o próximo só se o anterior der certo | `mkdir a && cd a` |

**Exemplo prático:** quantos usuários existem no sistema?

```bash
cat /etc/passwd | wc -l
```

---

### 🔑 Permissões

Cada arquivo tem **dono**, **grupo** e permissões para três tipos de pessoa.

```
-rwxr-xr--  1  bianca  estudos  4096  dez 20  script.sh
│└┬┘└┬┘└┬┘     │        │
│ │  │  │      │        └── grupo dono
│ │  │  │      └─────────── usuário dono
│ │  │  └────────────────── outros     (r--  = só leitura)
│ │  └───────────────────── grupo       (r-x  = ler e executar)
│ └──────────────────────── dono        (rwx  = ler, escrever, executar)
└────────────────────────── tipo: - arquivo, d pasta, l link
```

| Letra | Permissão | Valor numérico |
|:---:|---|:---:|
| `r` | Ler (read) | 4 |
| `w` | Escrever (write) | 2 |
| `x` | Executar (execute) | 1 |

Some os valores para formar cada dígito:

| Número | Cálculo | Permissão |
|:---:|:---:|:---:|
| `7` | 4+2+1 | `rwx` |
| `6` | 4+2 | `rw-` |
| `5` | 4+1 | `r-x` |
| `4` | 4 | `r--` |
| `0` | 0 | `---` |

**Comandos:**

```bash
chmod 755 script.sh        # dono: rwx | grupo: r-x | outros: r-x
chmod +x script.sh         # adiciona permissão de execução
chmod 600 chave_privada    # só o dono lê e escreve (ideal para chaves)
chown bianca:estudos arq   # troca dono e grupo
```

> 🔐 **Princípio do menor privilégio:** dê apenas as permissões necessárias. É uma das regras mais importantes em segurança.

---

### 👥 Usuários e grupos

| Comando | Função |
|---|---|
| `id` | Mostra seu usuário, UID e grupos |
| `sudo comando` | Executa um comando como administrador |
| `su - usuario` | Troca para outro usuário |
| `adduser nome` | Cria um usuário |
| `passwd usuario` | Altera a senha |
| `groups` | Lista seus grupos |

Arquivos importantes:

| Arquivo | Conteúdo |
|---|---|
| `/etc/passwd` | Lista de usuários do sistema |
| `/etc/shadow` | Hashes das senhas (só o root lê) |
| `/etc/group` | Lista de grupos |
| `/etc/sudoers` | Quem pode usar `sudo` (edite com `visudo`) |

> 💡 O usuário **root** tem poder total. No dia a dia, use um usuário comum e eleve com `sudo` só quando precisar.

---

### ⚙ Processos

Um **processo** é um programa em execução. Cada um tem um **PID** (identificador).

| Comando | Função |
|---|---|
| `ps aux` | Lista todos os processos |
| `top` ou `htop` | Monitor em tempo real |
| `kill PID` | Pede para um processo encerrar |
| `kill -9 PID` | Força o encerramento |
| `pkill nome` | Encerra pelo nome |
| `comando &` | Executa em segundo plano |
| `jobs` | Lista tarefas em segundo plano |
| `systemctl status serviço` | Estado de um serviço |
| `systemctl start/stop/restart serviço` | Controla serviços |

```mermaid
graph LR
    A["▶ Processo criado"] --> B["🟢 Em execução"]
    B --> C["😴 Aguardando"]
    C --> B
    B --> D["⏹ Finalizado"]
```

---

### 📦 Gerenciamento de pacotes

Em vez de baixar instaladores de sites, você instala programas pelo **gerenciador de pacotes** da sua distribuição.

| Ação | Debian / Ubuntu (`apt`) | Fedora (`dnf`) | Arch (`pacman`) |
|---|---|---|---|
| Atualizar a lista | `sudo apt update` | `sudo dnf check-update` | `sudo pacman -Sy` |
| Atualizar programas | `sudo apt upgrade` | `sudo dnf upgrade` | `sudo pacman -Syu` |
| Instalar | `sudo apt install nome` | `sudo dnf install nome` | `sudo pacman -S nome` |
| Remover | `sudo apt remove nome` | `sudo dnf remove nome` | `sudo pacman -R nome` |
| Buscar | `apt search nome` | `dnf search nome` | `pacman -Ss nome` |

---

### 🌐 Rede no Linux

| Comando | Função |
|---|---|
| `ip a` | Mostra interfaces e endereços IP |
| `ip route` | Mostra a tabela de rotas e o gateway |
| `ping -c 4 google.com` | Testa conectividade |
| `ss -tuln` | Lista portas abertas e em escuta |
| `traceroute destino` | Mostra o caminho até o destino |
| `dig dominio` | Consulta DNS |
| `curl -I https://exemplo.com` | Vê os cabeçalhos HTTP |
| `ssh usuario@servidor` | Acesso remoto seguro |
| `scp arquivo usuario@servidor:/pasta` | Copia arquivo por SSH |

> 📖 Quer entender os conceitos por trás desses comandos (IP, portas, DNS, TCP)? Veja meu guia de **Redes de Computadores** aqui no GitHub.

---

### 📝 Introdução ao Bash script

Um **script** é um arquivo com uma lista de comandos que o Bash executa em sequência. Ótimo para automatizar tarefas repetitivas.

**Exemplo: `backup.sh`**

```bash
#!/bin/bash
# Faz uma cópia compactada de uma pasta, com data no nome

ORIGEM="$HOME/documentos"
DESTINO="$HOME/backups"
DATA=$(date +%Y-%m-%d)

mkdir -p "$DESTINO"

if tar -czf "$DESTINO/backup-$DATA.tar.gz" "$ORIGEM"; then
    echo "✅ Backup concluído: backup-$DATA.tar.gz"
else
    echo "❌ Algo deu errado."
fi
```

**Como executar:**

```bash
chmod +x backup.sh    # dá permissão de execução
./backup.sh           # roda o script
```

**Conceitos básicos:**

| Conceito | Exemplo |
|---|---|
| Variável | `NOME="Bianca"` e uso com `$NOME` |
| Condicional | `if [ -f arquivo ]; then ... fi` |
| Laço | `for i in 1 2 3; do echo $i; done` |
| Argumentos | `$1`, `$2` (parâmetros passados ao script) |
| Comentário | `# texto ignorado` |

---

### 🔐 Linux e segurança

Boas práticas de proteção para o seu sistema:

- 🔄 **Mantenha tudo atualizado:** `sudo apt update && sudo apt upgrade`
- 👤 **Use usuário comum** e `sudo` só quando necessário
- 🔑 **Use chaves SSH** em vez de senha e proteja a chave privada com `chmod 600`
- 🧱 **Ative o firewall:** `sudo ufw enable` (no Ubuntu)
- 🚫 **Desative serviços que não usa** e confira portas abertas com `ss -tuln`
- 🔎 **Leia os logs** para saber o que aconteceu no sistema

**Onde olhar os logs:**

| Arquivo / comando | O que mostra |
|---|---|
| `/var/log/syslog` | Mensagens gerais do sistema |
| `/var/log/auth.log` | Logins, uso de `sudo` e tentativas de acesso |
| `journalctl -xe` | Logs do systemd (erros recentes) |
| `last` | Histórico de logins |

> ⚠️ **Aviso:** pratique técnicas de segurança apenas em máquinas que você possui ou tem autorização explícita para testar. Use máquinas virtuais e laboratórios feitos para isso.

---

### 🧾 Cheat sheet

```text
NAVEGAR        pwd  ls -la  cd  cd ..  cd ~
CRIAR          mkdir -p  touch
COPIAR/MOVER   cp -r  mv
APAGAR         rm  rm -r  rmdir          (sem lixeira!)
VER            cat  less  head  tail -f  wc -l
BUSCAR         find / -name  grep -ri
PERMISSÕES     chmod 755  chmod +x  chown
USUÁRIOS       whoami  id  sudo  su
PROCESSOS      ps aux  top  kill  systemctl
PACOTES        apt update  apt install
REDE           ip a  ping  ss -tuln  curl  ssh
AJUDA          man  --help
```

---

### 📚 Para continuar estudando

**Prática**
- [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/): jogo para treinar Linux no terminal
- [TryHackMe: Linux Fundamentals](https://tryhackme.com/): trilha guiada
- [Linux Journey](https://linuxjourney.com/): curso gratuito e visual (em inglês)

**Leitura**
- [Guia Foca Linux](https://www.guiafoca.org/): material completo em português
- Livro: *The Linux Command Line*, de William Shotts (gratuito online)

**Certificações**
- LPIC-1 (Linux Professional Institute)
- CompTIA Linux+

---

### 🤝 Contribuindo

Sugestões e correções são bem-vindas!

1. Faça um **fork** do repositório
2. Crie uma branch: `git checkout -b minha-melhoria`
3. Commit: `git commit -m "Melhora seção X"`
4. Push: `git push origin minha-melhoria`
5. Abra um **Pull Request**

---

<div align="center">

⭐ Se este material te ajudou, deixe uma estrela no repositório!

</div>
