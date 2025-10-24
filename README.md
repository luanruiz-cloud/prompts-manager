# Prompts‑Manager 📋
Gerenciador de prompts desenvolvido por [Luan Ruiz](https://github.com/luanruiz‑cloud) — disponível em: https://luanruiz‑cloud.github.io/prompts-manager/

---

## Visão Geral
Este projeto consiste em uma aplicação frontend simples que permite:
- Listar prompts já existentes;
- Pesquisar prompts via busca rápida;
- Criar/Adicionar novos prompts;
- Copiar ou salvar prompts para reutilização.

É ideal para quem trabalha com geração de texto (como com modelagem de linguagem) e precisa de uma ferramenta leve para organização e reutilização de prompts.

---

## Tecnologias
- HTML / CSS / JavaScript puro
- Deploy via GitHub Pages
- Interface responsiva para uso rápido em desktop e mobile

---

## Funcionalidades Principais
- **Busca de prompts**: campo para digitar e filtrar a lista de prompts existentes.
- **Adicionar prompt**: botão “Novo prompt” para inserir um novo item na lista.
- **Copiar prompt**: funcionalidade “Copiar” para duplicar o conteúdo do prompt para a área de transferência.
- **Salvar prompt**: “Salvar” para persistir ou marcar o prompt como favorito / reutilizável.
- **Menu / Navegação**: interface com menu para navegar entre opções (busca, novo, etc).

---

## Como Usar
1. Acesse a aplicação pelo link público ou clone o repositório.
2. Veja a lista de prompts pré‑carregados ou comece com a tela vazia.
3. Utilize a barra de busca para localizar rapidamente um prompt por palavra‑chave.
4. Para criar um novo prompt:
   - Clique em **“Novo prompt”**.
   - Insira o conteúdo do prompt.
   - Clique em **Salvar**.
5. Para reutilizar um prompt:
   - Clique em **Copiar** ao lado do prompt desejado.
   - Cole onde for necessário.
6. (Opcional) Modifique o CSS ou layout conforme seu estilo ou fluxo de trabalho.

---

## Instalação (Local)
```bash
git clone https://github.com/luanruiz‑cloud/prompts‑manager.git
cd prompts‑manager
# Abra o arquivo index.html no seu navegador
```

Se quiser servir localmente via servidor simples:
```bash
npx http‑server .
```

---

## Estrutura de Pastas
```
/prompts‑manager
  ├ index.html
  ├ css/
  ├ js/
  └ assets/
```
- `index.html` → ponto de entrada da aplicação
- `css/` → estilos visuais
- `js/` → scripts de busca, criação, cópia, salvamento de prompts
- `assets/` → imagens, ícones, logos

---

## Contribuições
Contribuições são bem‑vindas! Você pode:
- Reportar bugs ou sugerir melhorias no repositório do GitHub;
- Adicionar novas funcionalidades (ex: organização por categorias, tags, exportação/importação de prompts);
- Melhorar a interface e experiência do usuário.

Por favor, abra uma *issue* ou envie um *pull request* para contribuir.

---

## Licença
Este projeto está disponível sob (especifique aqui a licença, ex: MIT‑License).
Verifique o arquivo `LICENSE` no repositório para mais detalhes.

---

## Próximos Passos / Roadmap
- Adicionar suporte a categorias ou tags para prompts.
- Implementar filtragem avançada (por data, tipo, relevância).
- Exportar/importar prompts (JSON, CSV).
- Integração com APIs de geração de linguagem ou modelos (se aplicável).
- Autenticação de usuário para salvar prompts na nuvem.

---

## Contato
Desenvolvido por **Luan Ruiz** — github: [@luanruiz‑cloud](https://github.com/luanruiz‑cloud)
Se tiver dúvidas ou ideias, fique à vontade para entrar em contato via GitHub.

---

Obrigado por usar o Prompts‑Manager! 🚀
