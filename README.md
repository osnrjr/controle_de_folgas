# Controle de Folgas

Programa para montar e imprimir a escala de folgas da equipe: setores, pessoas, escalas (5x2, 5x1, 4x2, 12x36 e outras),
trocas, férias e tipos de dia. Funciona no próprio computador, sem instalação, sem login e sem servidor.

> **Usou o programa?** Conte como foi nesta [pesquisa de 2 minutos](https://forms.gle/KojYWz9KrHKUbsfM7). As respostas são
> anônimas: a pesquisa não coleta e-mail nem nome.

## Baixar

Baixe o `.zip` da versão mais recente em [Releases](https://github.com/osnrjr/controle_de_folgas/releases/latest)
e extraia em uma pasta. Precisa de Windows 10 ou 11, de 64 bits.

## Usar

1. Abra `ControleDeFolgas.exe`. Uma janela de texto se abre: **mantenha-a aberta** enquanto usar o programa.
2. O programa abre <http://127.0.0.1:8078/> no Google Chrome, no Firefox ou no Edge, nesta ordem, conforme o que houver no
   computador. Se nenhum abrir, acesse o endereço no seu navegador.
3. Para encerrar, feche a janela de texto.

O menu **Tutorial** mostra cada tela e tem um botão para abrir a **demonstração**, com dados fictícios e um **passo a passo**
guiado pelas telas, que se pode pausar, voltar, avançar ou deixar tocando.

## Tutorial

O mesmo do menu **Tutorial**, com dados fictícios.

### 1. Setores: comece por aqui

![Tela: Setores: comece por aqui](imagens/setores.png)

- Crie os setores e escolha a cor de cada um. Ela aparece na escala e na impressão.
- Responsável, ramal e observação são opcionais. “Desativar” tira o setor da escala sem apagar nada.
- “Excluir” só funciona quando não há ninguém no setor, e pede que você digite o nome dele.

### 2. Cadastro de escalas

![Tela: Cadastro de escalas](imagens/escalas.png)

- Inclua as escalas que a empresa usa: em horas (12x36, 24x48), semanal (5x2, 4x3), em semanas alternadas ou corrida (5x1, 4x2).
- O sistema recusa o que não fecha: uma escala semanal precisa somar 7 dias.
- Uma escala gravada não é editada. Inclua outra e exclua a antiga quando ninguém mais estiver nela.

### 3. Pessoas e escalas

![Tela: Pessoas e escalas](imagens/pessoas.png)

- “Nova pessoa”: nome completo, nome de exibição (o que aparece na escala), documento (opcional) e setor.
- Depois do cadastro, escolha a escala da pessoa e a data em que começa.
- Na ficha, a linha do tempo mostra as escalas da pessoa. Quando ela sair, use “Desativar”: some da escala sem apagar nada.

### 4. Escala: a tela do dia a dia

![Tela: Escala: a tela do dia a dia](imagens/escala.png)

- Cada setor aparece com a sua cor. Os dias trazem o nome da pessoa (ou “Trabalhado”), FOLGA, FÉRIAS e os outros tipos.
- Use “Semana anterior” e “Próxima semana”, ou escolha setor, data e quantas semanas ver nos filtros. Mudar já atualiza.
- Borda tracejada: dia mudado à mão. Os avisos embaixo de cada setor apontam muitos dias seguidos de trabalho.

### 5. Mudar só um dia, com o lápis

![Tela: Mudar só um dia, com o lápis](imagens/lapis.png)

- Clique no lápis ao lado do nome, na semana desejada. A linha abre com a faixa “Escolha e clique nos dias”.
- Escolha o tipo (Folga, Trabalhado, Atestado…) e clique nos dias. O dia pintado fica com contorno laranja: ainda não foi salvo. Repetir o mesmo tipo desfaz.
- “Concluir” salva todos os dias pintados de uma vez e fecha a linha; “Cancelar” descarta. Só aqueles dias mudam: as outras semanas continuam iguais.

### 6. Mudar a escala daqui para frente

![Tela: Mudar a escala daqui para frente](imagens/mudar-escala.png)

- Clique no nome da pessoa, na Escala. O formulário mostra a escala atual.
- Escolha a data em “Vale a partir de” (hoje ou depois) e a escala nova.
- O que já passou não muda, nem quando a escala é excluída.

### 7. Trocar folga

![Tela: Trocar folga](imagens/trocar.png)

- Informe a pessoa, a folga em que ela vai trabalhar e o dia em que vai folgar.
- Com um colega, ele faz o inverso. Vale só para os dois dias informados.

### 8. Férias

![Tela: Férias](imagens/ferias.png)

- Lance o período de férias: primeiro e último dia. Na escala, esses dias aparecem como FÉRIAS.
- Para mudar um período, edite-o aqui. Para um dia avulso, use o lápis.

### 9. Tipos de dia

![Tela: Tipos de dia](imagens/tipos.png)

- Trabalhado, Folga e Férias são do sistema. Crie outros, como Atestado ou Treinamento, com nome e cor.
- Um tipo desativado ou excluído sai do lápis, mas os dias já pintados com ele continuam.
- No Trabalhado, escolha o que aparece no dia: o nome de exibição da pessoa ou a palavra. Vale para todos.

### 10. Imprimir e exportar

![Tela: Imprimir e exportar](imagens/imprimir.png)

- Escolha setor, data e semanas: o sistema monta folhas A4 sem cortar nenhuma semana.
- “Imprimir” abre a impressão do navegador. “Exportar” baixa a mesma escala em planilha do Excel, uma aba por setor.

### 11. Importar e exportar pessoas

![Tela: Importar e exportar pessoas](imagens/dados.png)

- Para cadastrar muita gente de uma vez, baixe o modelo, preencha no Excel e escolha o arquivo aqui.
- As colunas verdes, Nome completo e Setor, são obrigatórias. As azuis podem ficar em branco e ser definidas depois.
- Você confere tudo antes de gravar. Quem já está cadastrado muda só de hoje em diante.

### 12. Histórico

![Tela: Histórico](imagens/historico.png)

- Mostra o que mudou, e quando: dias, trocas, férias, escalas e cadastros.
- O programa só acrescenta: nada ali é alterado nem apagado.

### 13. Configurações

![Tela: Configurações](imagens/configuracoes.png)

- Semanas lado a lado, avisos, calendário, primeiro dia da semana e ID das pessoas.
- Mudam só como a escala aparece, na tela e no papel: as folgas continuam as mesmas. O primeiro dia da semana vale para a escala, a impressão, a planilha e o calendário.
- No fim da tela está o endereço do arquivo com os dados. O padrão é a pasta Documentos/ControleDeFolga.

## Onde ficam os dados

Em `Documentos\ControleDeFolga`, na pasta do usuário. Para uma cópia de segurança, feche o programa e copie a pasta inteira.
Os dados não são cifrados: proteja o computador e as cópias como protegeria a planilha da equipe.

Para usar outro arquivo: `ControleDeFolgas.exe -banco D:\Escalas\folgadb.sqlite3`

## Internet

- **Ver, imprimir e exportar:** não precisa.
- **Alterar dados:** a cada 8 horas, o programa confirma a data em um destes serviços. Nenhum dado seu é enviado.
  - <https://www.google.com/generate_204>
  - <https://ntp.br/>
  - <https://www.microsoft.com/>

## Atualizar

Feche o programa, troque o `.exe` pelo novo e abra de novo. Os dados não ficam junto do programa e são mantidos.
A versão em uso aparece no fim do menu.

## Conferir o arquivo

Cada release traz o SHA-256 do `.zip`. No PowerShell, na pasta do arquivo:

```powershell
Get-FileHash .\ControleDeFolgas-*.zip
```

O programa não tem assinatura digital: o Windows ou o antivírus podem avisar na primeira vez, e o Controle Inteligente de
Aplicativos do Windows 11, quando ligado, pode impedir a abertura. Baixe só desta página e, se o código não for igual, não
abra o arquivo.

## Licença

Uso gratuito, com todos os direitos reservados: não é permitido redistribuir, vender nem modificar sem autorização. O texto completo
(`LICENCA.txt`) e as licenças dos componentes de terceiros (`LICENCAS-DE-TERCEIROS.txt`) estão dentro do `.zip`.
