# MyFinance

App de controle financeiro pessoal para **Linux**, distribuído como **AppImage**. Os dados
ficam apenas no seu computador: não há conta, servidor próprio, sincronização ou telemetria.

[Baixar a versão mais recente](https://github.com/coluce/myfinance/releases/latest) ·
[Conhecer o site](https://coluce.github.io/myfinance/)

![Visão geral do MyFinance, com receitas, despesas, saldo do mês e gastos por categoria](img/screenshot.png)

*Captura da versão 1.1.1 com os dados de exemplo do próprio aplicativo.*

## O que ele faz

- Painel do mês com saldo, receitas, despesas, tendência e gasto por categoria.
- Movimentações e orçamentos mensais por categoria.
- Importação e exportação CSV.
- Backup completo em JSON: manual ou automático, em uma pasta escolhida (inclusive uma pasta sincronizada com a nuvem).
- Tour de boas-vindas na primeira abertura, explicando as telas e o backup, com opção de reabrir em Ajustes. Após limpar os dados locais, o tour volta a aparecer.
- Aba **Sobre** com versão, plataforma, armazenamento, links do site e das versões publicadas e verificação de atualizações sob demanda.
- Tema claro e escuro, seguindo (e memorizando) a sua escolha.
- Sons discretos na navegação e nas ações principais, sintetizados, ligados por padrão e com opção de desligar em Ajustes.
- Funciona offline depois de baixado (veja [Dados e privacidade](#dados-e-privacidade) sobre o uso de rede).

## Instalação

Baixe o arquivo `.AppImage` em
[Releases](https://github.com/coluce/myfinance/releases/latest). Na pasta do download, dê
permissão de execução e abra:

```bash
chmod +x MyFinance-1.1.1-x86_64.AppImage
./MyFinance-1.1.1-x86_64.AppImage
```

Os comandos desta página usam a versão 1.1.1; se baixar outra, troque o número no nome do arquivo.

**Requisitos:** Linux x86_64. Testado no Ubuntu 24.04 (glibc 2.39). O arquivo tem cerca de 126 MB.

O AppImage precisa do FUSE 2: pacote `libfuse2t64` no Ubuntu 24.04 ou mais novo e `libfuse2` em
versões anteriores. Sem ele, use:

```bash
./MyFinance-1.1.1-x86_64.AppImage --appimage-extract-and-run
```

### Atalho no menu e ícone na barra de tarefas (opcional)

Abrir o AppImage diretamente não cria um atalho no sistema e, no GNOME, a janela pode aparecer
com um ícone genérico. Para registrar o aplicativo só para o seu usuário, sem `sudo`, com o
FUSE 2 instalado, rode na pasta do download:

```bash
mkdir -p ~/Applications ~/.local/share/applications ~/.local/share/icons/hicolor/512x512/apps
mv MyFinance-1.1.1-x86_64.AppImage ~/Applications/MyFinance.AppImage
chmod +x ~/Applications/MyFinance.AppImage

# copia o ícone que já vem dentro do AppImage
cd "$(mktemp -d)"
~/Applications/MyFinance.AppImage --appimage-extract usr/share/icons/hicolor/512x512/apps/myfinance.png
cp squashfs-root/usr/share/icons/hicolor/512x512/apps/myfinance.png ~/.local/share/icons/hicolor/512x512/apps/

cat > ~/.local/share/applications/myfinance.desktop <<EOF
[Desktop Entry]
Type=Application
Name=MyFinance
Comment=Controle financeiro pessoal
Exec="$HOME/Applications/MyFinance.AppImage" %U
Icon=myfinance
Terminal=false
Categories=Office;Finance;
StartupWMClass=myfinance
EOF
```

Para desfazer o atalho, apague `~/.local/share/applications/myfinance.desktop` e
`~/.local/share/icons/hicolor/512x512/apps/myfinance.png`. Seus dados não são afetados.

## Dados e privacidade

- Os dados ficam em `~/.config/myfinance/` (armazenamento local do Chromium), em uma base
  LevelDB — não em um arquivo JSON simples. Na primeira abertura após a renomeação, o
  perfil antigo de `~/.config/orcar/` é migrado automaticamente; feche o app antigo antes.
- A chave interna `orcar-budget-v1` e a origem `app://orcar` são mantidas como legado para
  preservar os dados; elas não aparecem na interface.
- **Não são criptografados**: quem tiver acesso à sua pasta de usuário consegue lê-los.
- **Backup:** exportação/importação manual de um JSON completo em Ajustes; no desktop, é
  possível escolher uma pasta e gravar um backup automático por dia (retenção de 7, 30 ou
  90 arquivos). O CSV continua disponível para planilhas. O app não envia nada para a
  nuvem: se a pasta escolhida for sincronizada, quem envia é o cliente de sincronização.
- O backup também é texto puro; use uma pasta segura.
- **Uso de rede:** a verificação de atualizações, na aba Sobre, consulta a API pública do GitHub
  somente quando você clica. Além disso, na versão 1.1.1 o Electron, base do aplicativo, pode
  baixar sozinho um dicionário ortográfico de um servidor do Google ao abrir. Nenhuma das duas
  requisições inclui seus dados financeiros.

## Sobre este repositório

O aplicativo é feito em React Native Web (Expo) e empacotado com Electron. Este repositório
reúne a página do projeto e as versões publicadas; o código-fonte do aplicativo não está aqui.

```text
.
├── index.html          # página do projeto, publicada no GitHub Pages
└── img/                # ícone, favicon e captura de tela
```

## Licença

Projeto pessoal, sem licença definida. Todos os direitos reservados ao autor.
