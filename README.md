# Ritmo 1.0.0 · Piquinho Software

## GitHub Pages

1. Cria o repositório ritmo. Extrai o ZIP e coloca o conteúdo na raiz de main. O index.html fica ao lado de sw.js.
2. Em Settings → Pages → Build and deployment escolhe Deploy from a branch, main e / (root). Guarda.
3. Aguarda a publicação e abre a ligação HTTPS indicada pelo GitHub. Não uses a vista de ficheiros do repositório.
4. No Android usa Instalar aplicação ou Adicionar ao ecrã principal. No iPhone usa Safari → Partilhar → Adicionar ao ecrã principal.
5. Abre primeiro com rede. Fecha e volta a abrir em modo de voo para validar a cache. As fontes externas precisam de rede.

## Antes de começar

Configura ritmos, limites e perfil. As velocidades iniciais são exemplos. As zonas cardíacas são aproximações. O telefone não lê a pulsação nem controla a máquina. Pausar no Ritmo não pára a passadeira. Ajusta a máquina em segurança antes de interagir com o telefone.

Mantém a aplicação visível. Ocultá-la pausa o cronómetro. Ao regressar confirma a etapa e retoma manualmente. Voz, som e bloqueio automático dependem do dispositivo. A recuperação usa pontos de gravação locais de cerca de 5 segundos. O treino livre é um cronómetro sem etapas. Os programas são colecções de percursos com progressão manual, não planos clínicos nem preparação completa para provas.

## Dados e manutenção

O armazenamento é local ao navegador, origem e caminho. Não há migração dos protótipos. Exporta JSON nas definições antes de limpar dados. O ficheiro contém informação pessoal. Nunca o publiques no repositório. Esta versão não importa cópias. Evita abrir duas sessões em paralelo.

Para testar no PC executa python3 -m http.server 8000 na raiz e abre http://localhost:8000/. Para actualizar, incrementa version em sw.js, revê a lista de recursos e fecha todas as janelas da versão anterior.
