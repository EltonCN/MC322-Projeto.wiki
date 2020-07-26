A partir das classes implementadas para o StageCreator, é possível carregar estágios escritos no disco a partir de arquivos xml. Isso funciona a partir do seguinte conjunto de classes e interfaces:

* Stage: Interface que simboliza que alguma classe contém informações sobre um estágio

* StageIdentifier: Interface de classes que contém referências ou caminhos para estágios


* EntityPrototype: armazena os dados de uma entidade que será instanciada, e a instancia (PrototypableEntity é uma interface de entidades capazes de gerar protótipos)

* StageMemento (Stage): armazena como o estágio esteve em algum momento (pode ser o inicial), e para isso contém as EntityPrototypes

* StagePrototype (Stage e StageIdentifier): armazena o estado inicial do estágio e um memento para como esteve após o jogador sair dele (para recarregar o estágio no mesmo estado caso ele volte)


* StagePrototypeFile(StageIdentifier): armazena o caminho para algum arquivo de estágio, e utiliza o "PrototypeLoader" para carregar ele. É utilizado para fazer possíveis entidades que carreguem referências para StagesPrototypes não precisem saber diretamente como lidar com arquivos.

* PrototypeLoader: carrega um StagePrototype a partir de um arquivo .xml

### Cadeia de funcionamento

Uma entidade que altere o estágio deve carregar um StagePrototypeFile (SPF), e enviá-lo para o PrototypeStageCreatorService. Ele então solicitará ao identificador o estágio, e para isso o SPF pedirá ao PrototypeLoader carregar o StagePrototype, e retornará ele para o serviço. O serviço pedirá então ao protótipo do estágio anterior que se descarregue, e ao novo que se carregue, ambas as operações removendo e inserindo entidades no StorageService.

Quando StagePrototype se descarregar, irá salvar uma cópia de todas as entidades que estavam carregadas em um memento. Quando for carregada, irá utilizar esse memento no lugar de suas entidades padrões.

# Padrão dos arquivos XML:

Um conjunto de entidades é especificado no arquivo a partir de um nó "entity":

``` xml
<prototype>
	<entity classname="nome.completo.da.classe">
		<pose x="posiçãoX" y="posiçãoY" angle="ângulo" />
	</entity>

        <entity classname="nome.completo.da.classe">
		<pose x="posiçãoX" y="posiçãoY" angle="ângulo" />
	</entity>
       
        ...
</prototype>
```

Caso o construtor da entidade requira um argumento, é possível especificá-lo, seja ele um tipo primitivo:

``` xml
<prototype>
	<entity classname="nome.completo.da.classe">
		<pose x="posiçãoX" y="posiçãoY" angle="ângulo" />

		<arg classname="tipo.primitivo" value="valor para tipos primitivos" /> ← argumento de tipo primitivo
                <arg classname="tipo.primitivo" value="valor para tipos primitivos" />
                ...
	</entity>
</prototype>
```

Seja ele um tipo não primitivo, sendo possível criar uma árvore de objetos a serem instanciados para seu construtor até chegar em tipos primitivos:

``` xml
<prototype>
	<entity classname="nome.completo.da.classe">
		<pose x="posiçãoX" y="posiçãoY" angle="ângulo" />

		<arg classname="nome.completo.da.classe"> ← argumento de tipo não primitivo
                       <arg classname="tipo primitivo" value="valor"/>
                       
                       <arg clasname="nome.completo.da.classe"> 
                             ...
                       </arg>
		</arg>

                ...
	</entity>
</prototype>
```