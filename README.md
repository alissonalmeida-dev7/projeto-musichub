# 🎵 MusicHub

> Navegue nos melhores sons, de qualquer lugar, a qualquer hora.

MusicHub é o protótipo front-end de uma plataforma de streaming de músicas, desenvolvido como projeto do curso de **Desenvolvimento de Sistemas** no **SENAI Paulo Antonio Skaf**. O projeto reúne as telas principais de um app de música, com versões para usuários logados e não logados.

## 📸 Telas do projeto

| Tela | Pasta |
|------|-------|
| Login | `login/` |
| Home | `home/` |
| Explorar | `explore/` |
| Favoritos | `favoritos/` |
| Cápsula Sonora (resumo de atividade do mês) | `capsulaSonora/` |
| Estações | `tela_Estacoes/` |
| Música | `tela-musica/` |
| Álbum | `tela-album/` |
| Artista | `tela-artista/` |
| Playlist | `tela-playlist/` |
| Configurações (conta, personalizar, informações) | `configurações/` |
| Versões para usuários não logados | `usuarios_nao_logados/` |

## ✨ Funcionalidades

- Navegação entre as telas por menu lateral
- Tela de login com botão de mostrar/ocultar senha
- Seção de músicas recomendadas, novidades da semana, artistas e estações
- Favoritos
- **Cápsula Sonora:** resumo mensal da atividade do usuário (minutos ouvidos, artista mais ouvido)
- Player de música fixo na tela
- Configurações de conta e personalização
- Versão alternativa das telas para quem não está logado
- Transições suaves entre páginas (`@view-transition`)

## 🛠️ Tecnologias

- **HTML5**
- **CSS3** (variáveis CSS, `color-mix`, estilo global compartilhado em `style/global.css`)
- **JavaScript** (interações simples de interface)
- [Font Awesome](https://fontawesome.com/) para ícones
- [Google Fonts – Oswald](https://fonts.google.com/specimen/Oswald) como fonte principal

## 🎨 Paleta de cores

| Cor | Hex |
|-----|-----|
| Azul escuro | `#1D3557` |
| Azul médio | `#457B9D` |
| Texto suave | `#A0EEE4` |
| Vermelho | `#E63946` |
| Fundo escuro | `#0A1622` |

## 🚀 Como executar

Não é necessário instalar nada.

```bash
# 1. Clone o repositório
git clone https://github.com/alissonalmeida-dev7/projeto-musichub.git

# 2. Entre na pasta
cd projeto-musichub
```

Depois, escolha uma das opções:

- **Direto no navegador:** abra o arquivo `home/home.html`.
- **Com Live Server (VS Code):** clique com o botão direito em `home/home.html` e escolha *Open with Live Server*. A porta configurada no projeto é a `5501`.

## 📁 Estrutura de pastas

```
projeto-musichub/
├── capsulaSonora/
├── configurações/
├── explore/
├── favoritos/
├── home/
├── imgs/
├── login/
├── style/            # global.css (variáveis e estilos compartilhados)
├── tela-album/
├── tela-artista/
├── tela-musica/
├── tela-playlist/
├── tela_Estacoes/
└── usuarios_nao_logados/
```

## 🚧 Status

Projeto em desenvolvimento. Atualmente é apenas front-end (sem back-end ou banco de dados).

## 👥 Equipe

Projeto desenvolvido por alunos do curso de Desenvolvimento de Sistemas do SENAI Paulo Antonio Skaf:

| Nome | GitHub |
|------|--------|
| Alisson Almeida | [@alissonalmeida-dev7](https://github.com/alissonalmeida-dev7) |
| Fabricio Honorato | [@FabricioHonorato](https://github.com/FabricioHonorato) |
| Guilherme Oliveira | [@guilherme-fo](https://github.com/guilherme-fo) |
| Heitor Barreto Silva | [@HeitorBarretoSilva](https://github.com/HeitorBarretoSilva) |
| Nicolas Lopes | [@nicolasmlopes7-educacional](https://github.com/nicolasmlopes7-educacional) |
| Vinicius Maniezo Alves | [@viniciusmaniezo11](https://github.com/viniciusmaniezo11) |
