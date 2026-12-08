# Linux One

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/PT-Português-6b7280?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="README.md"><img src="https://img.shields.io/badge/EN-English-1D4ED8?style=for-the-badge" alt="English"></a>
</p>

<p align="center">
  <a href="https://www.pensarbem.com.br/linux-one"><img src="../docs/covers/linux-one-en.png" alt="Capa Linux One" width="280"></a>
</p>


Terminal, shell, and the tools of the working day. Docker, CI, and Cloud stand on this floor.

<p align="center">
  <a href="https://www.pensarbem.com.br/linux-one"><img src="https://img.shields.io/badge/Preview-Pensar_Bem-009739?style=for-the-badge" alt="Preview"></a>
  <a href="https://www.amazon.com.br/dp/B0HQ4WJMMV"><img src="https://img.shields.io/badge/Amazon-buy-FF9900?style=for-the-badge" alt="Amazon"></a>
</p>

## Architecture

```mermaid
flowchart LR
  SH[Shell] --> FS[Arquivos]
  SH --> PROC[Processos]
  SH --> REDE[Rede]
```


## How to follow the book

This title teaches the tool in the environment itself — the shell, the pipeline, the cloud account. There is no single image that replaces that. Open `pt/capitulos/` at the chapter you are reading and run the example; the book shows the expected output.



Portuguese sources are in [`pt/`](../pt/). `capitulos/` follows the book. `projeto-final/`, if it's there, is the system at the last chapter.

## How this book connects

- **[Docker One](../../docker-one/en/README.md)** — the container is a cropped Linux
- **[CI/CD One](../../cicd-one/en/README.md)** — the runner is a Linux that runs your script
- **[Cloud One](../../cloud-one/en/README.md)** — the VM is Linux with a bill

## License

Companion code is MIT (Thiago Nogueira / Editora Pensar Bem). Book text, covers and art belong to the publisher.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [technology catalog](https://www.pensarbem.com.br/tecnologia)
