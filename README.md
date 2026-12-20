# Horários 2026/27 — app Android

A app (o ficheiro `www/index.html`) é embrulhada com o **Capacitor** e o **GitHub Actions** gera o APK automaticamente.

## Como pôr a funcionar (uma vez)

1. Em github.com, cria um repositório novo (pode ser **privado**). Ex.: `horarios-app`.
2. Carrega **todo o conteúdo** deste zip para o repositório (Add file → Upload files) e confirma (Commit).
   - Confirma que a pasta **`.github/workflows`** ficou lá. Se o teu computador esconder pastas começadas por ponto e ela não aparecer, cria-a à mão: *Add file → Create new file*, escreve o nome `.github/workflows/build-apk.yml` e cola o conteúdo do ficheiro com o mesmo nome.
3. Vai ao separador **Actions**. O trabalho **"Gerar APK"** arranca sozinho (demora cerca de 5 minutos).
4. Quando ficar verde, vai a **Releases** (à direita, na página do repositório) e descarrega o ficheiro `Horarios-2026-27-vN.apk` no telemóvel.
5. No Android, abre o ficheiro e autoriza "instalar apps de origem desconhecida" quando pedir.

## Atualizar a app

- Substitui `www/index.html` pela versão nova e faz Commit.
- O GitHub gera um APK novo com um número de versão maior. Instala por cima do anterior: as definições guardadas mantêm-se.
- Também podes correr à mão: Actions → Gerar APK → *Run workflow*.

## O que está aqui

| Ficheiro | Para quê |
|---|---|
| `www/index.html` | A aplicação (dados do horário incluídos) |
| `capacitor.config.json` | Nome da app ("Horários") e identificador `pt.aejb.horarios` |
| `assets/` | Ícone e ecrã de arranque (claro e escuro) |
| `keystore/debug.keystore` | Chave de assinatura fixa, para que cada versão nova instale por cima da anterior |
| `.github/workflows/build-apk.yml` | Receita que o GitHub segue para gerar o APK |
| `package.json`, `package-lock.json` | Versões fixas do Capacitor 6.2.4 |

## Notas

- A app funciona sem internet. Sem rede, a letra Inter passa para a letra do sistema (Roboto).
- A chave em `keystore/` serve só para uso pessoal (APK de testes, não para a Play Store). Se perderes este ficheiro, a próxima versão terá de ser instalada depois de desinstalar a anterior.
