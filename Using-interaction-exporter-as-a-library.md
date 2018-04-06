## Installation
To use Interaction exporter as a library, add it to your project using maven.

```xml
<dependencies>
	<dependency>
		<groupId>org.reactome.server.tools</groupId>
		<artifactId>interaction-exporter</artifactId>
		<version>1.0.0-SNAPSHOT</version>
	</dependency>
	<!-- More dependencies -->
</dependencies>
```

## Usage
As any project using graph core, you must initialise the Graph Core to connect to the Reactome graph database:
```java
ReactomeGraphCore.initialise(host, port, user, password, GraphCoreConfig.class);
```
*GraphCoreConfig* should extend Neo4jConfig (see https://github.com/reactome/graph-core)
```java
/**
 * Config the neo4j graph data base.
 *
 * @author Chuan-Deng dengchuanbio@gmail.com
 */
@org.springframework.context.annotation.Configuration
@ComponentScan(basePackages = {"org.reactome.server.graph"})
@EnableTransactionManagement
@EnableNeo4jRepositories(basePackages = {"org.reactome.server.graph.repository"})
@EnableSpringConfigured
public class GraphCoreConfig extends Neo4jConfig {
	private SessionFactory sessionFactory;
	private Logger logger = LoggerFactory.getLogger(GraphCoreConfig.class);

	@Bean
	public Configuration getConfiguration() {
		Configuration config = new Configuration();
		config.driverConfiguration()
//                .setDriverClassName(System.getProperty("neo4j.driver")) // <neo4j.driver>org.neo4j.ogm.drivers.http.driver.HttpDriver</neo4j.driver>
				.setDriverClassName("org.neo4j.ogm.drivers.http.driver.HttpDriver")
				.setURI("http://".concat(System.getProperty("neo4j.host")).concat(":").concat(System.getProperty("neo4j.port")))
				.setCredentials(System.getProperty("neo4j.user"), System.getProperty("neo4j.password"));
		return config;
	}

	@Override
	@Bean
	public SessionFactory getSessionFactory() {
		if (sessionFactory == null) {
			logger.info("Creating a Neo4j SessionFactory");
			sessionFactory = new SessionFactory(getConfiguration(), "org.reactome.server.graph.domain");
		}
		return sessionFactory;
	}
}
```

To create a list of interactions in a certain object:
```java
List<Interaction> interactions = InteractionExporter.stream(exporter -> exporter.setObject("R-HSA-182548"))
		.collect(Collectors.toList());
```
The *stream* method gives you an instance of InteractorExporter that you can configure. As a result, you get a stream of Interactions.

Example of exploring all Homo sapiens interactions:
```java
List<Interaction> interactions = InteractionExporter.stream(exporter -> exporter.setSpecies("Homo sapiens"))
		.collect(Collectors.toList());
```
As objects in reactome contain an arbitrary number of components, and to avoid a large amount of interactions, there is a limit in the size of the objects that you can configure.
```java
List<Interaction> interactions = InteractionExporter.stream(exporter -> exporter
			.setSpecies("Homo sapiens")
			.setMaxUnitSize(10))
		.collect(Collectors.toList());
```
In the same line of avoiding many interactions, those interactions where at least one of the participants is a small molecule can be discarded:
```java
List<Interaction> interactions = InteractionExporter.stream(exporter -> exporter
			.setSpecies("Homo sapiens")
			.setMaxUnitSize(10)
			.setSimpleEntityPolicy(SimpleEntityPolicy.NONE))
		.collect(Collectors.toList());
```
Usually, interactions are exported to a file. We support two types of files: PSI-MITAB (v2.7) and TSV. Use the InteractionWriter subclasses to export.

```java
OutputStream os = new FileOutputStream("Homo.sapiens.tab27");
InteractionWriter writer = new Tab27Writer(os);
InteractionExporter.stream(exporter -> exporter
		.setMaxUnitSize(8)
		.setSimpleEntityPolicy(SimpleEntityPolicy.NON_TRIVIAL)
		.setSpecies("Homo sapiens"))
		.forEach(writer::write);
```
