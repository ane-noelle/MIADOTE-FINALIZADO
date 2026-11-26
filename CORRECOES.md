# O que foi corrigido e melhorado

## Defeitos que quebravam as páginas
| Problema | Onde | Correção |
|---|---|---|
| Erro de JavaScript em **todas** as páginas (`getElementById("adocaoForm")` é `null`) — nenhum script rodava | `wwwroot/js/miaudote.js` | JS reescrito; cada recurso verifica se o elemento existe |
| HTML malformado: `<apets …`, `</div>` sobrando, `<section>`/`<div>` sem fechar. O **rodapé inteiro virava link** e os botões do final sumiam | `Sobre.cshtml`, `ComoFunciona.cshtml`, `_Layout.cshtml` | Marcação refeita, com links por `asp-controller/asp-action` |
| CSS com 5.840 linhas de remendos sobrepostos (header com alturas diferentes por página, botões com fonte padrão) | `miaudote.css` | Folha única e organizada (~650 linhas), mesma identidade visual |
| Fonte Poppins nunca era carregada (caía em Arial) | `_Layout` | Google Fonts + fontes de reserva |
| Sem menu no celular | `_Layout` | Menu hambúrguer acessível; todas as telas responsivas |
| Formulários sem mensagens de validação / jQuery nunca carregado | Views de formulário | Validação cliente + servidor em todos os formulários |
| Clique em "Enviar" podia ser "perdido" quando a mensagem de erro sumia e o layout pulava | CSS | Espaço das mensagens de erro reservado |
| Contato gravava sem validar (campos nulos quebravam o banco) e imprimia dados no console | `ContatoController` | Validação com `ModelState`, sem `Console.WriteLine` |
| Aviso do compilador MVC1004: parâmetro com mesmo nome da propriedade (binding incorreto) | `ContatoController` | Parâmetro renomeado |
| `array.Contains()` em consulta EF quebra no .NET 10 (`ReadOnlySpan`) | `AdocaoController` | Uso de `List<>` |
| Projeto não subia num clone novo (sem string de conexão; `dotnet ef` exigia arquivo ignorado pelo git) | `appsettings.json`, `AppDbContextFactory` | Conexão padrão no `appsettings.json`; arquivo de dev opcional |
| Imagens gigantes (hero 2,8 MB, `.jpg` que era PNG) | `wwwroot/imagens` | Otimizadas (hero 0,9 MB; demais ~100 KB) e extensões corretas |

## Páginas públicas dinâmicas
- **Animais** (`/Animais`) agora está no menu e os filtros **funcionam** (cidade, espécie, porte, busca por texto), com paginação e URL compartilhável.
- **Home** mostra os destaques mais recentes e a busca leva para `/Animais`. Contadores reais.
- **Detalhes** mostra a situação do animal e só oferece "Quero adotar" quando está disponível.
- **Solicitar adoção** impede pedido duplicado (mesmo e-mail + animal em andamento) e bloqueia animal indisponível.
- Páginas 404/erro amigáveis, item de menu ativo, avisos (toast) de sucesso/erro.

## Área administrativa
- Autorização por filtro único (`[AdminAutorizado]`) em vez de `EstaLogado()` repetido; volta para a página pedida após o login; logout via POST.
- Login: credenciais na configuração (não mais no código), comparação em tempo constante, proteção anti-CSRF.
- **Painel** com contadores reais e listas recentes.
- **Animais:** edição de **todos** os campos (antes só 3), temperamentos, idade em anos+meses, troca de foto (apaga a antiga), desativar/**reativar** (antes só desativava), selects vindos do banco.
- **Solicitações:** filtros por status, tela de análise com todos os dados, observação interna e fluxo completo até "Concluída" — que **sincroniza o status do animal** (antes aprovar não mudava nada e "Adoções realizadas" nunca saía de 0).
- **Mensagens:** marcar respondida/pendente, responder por e-mail, excluir (o campo `Respondida` existia mas não era usado).
- **Cadastros (novo):** CRUD de espécies, cidades e temperamentos — antes eram fixos no HTML do formulário.
- Upload de foto: validação de tamanho, extensão e conteúdo real (JPG/PNG).

## Não alterado
Modelos, banco e migrations (nenhuma migration nova é necessária), `SiteAntigo/`.
