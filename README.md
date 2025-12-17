# -Criando-um-Blog-com-Angular-Decola-Tech-
 Criando um Blog com Angular
Projeto: Criando um Blog com Angular para desafio Avanade em código Java (COMPLETO)

Este projeto consiste em um sistema de blog com:

Frontend em Angular

Backend Java Spring Boot completo

CRUD completo de posts

Banco de dados H2 integrado

Arquitetura corporativa

API REST consumível

Ideal para usar em processos da Avanade.

🔷 PARTE 1 – BACKEND JAVA COMPLETO (Spring Boot)
📌 1️⃣ Dependências Maven (pom.xml)
<dependencies>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <scope>runtime</scope>
    </dependency>

    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
    </dependency>

</dependencies>

📌 2️⃣ Classe Principal
@SpringBootApplication
public class BlogApplication {
    public static void main(String[] args) {
        SpringApplication.run(BlogApplication.class, args);
    }
}

📌 3️⃣ Entidade Post
@Entity
@Table(name = "posts")
@Data
@NoArgsConstructor
@AllArgsConstructor
public class Post {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;

    private String subtitle;

    @Column(columnDefinition = "TEXT")
    private String content;

    private String author;

    private LocalDate createdAt;
}

📌 4️⃣ Repository
public interface PostRepository extends JpaRepository<Post, Long> { }

📌 5️⃣ Service
@Service
@RequiredArgsConstructor
public class PostService {

    private final PostRepository repository;

    public List<Post> findAll() {
        return repository.findAll();
    }

    public Optional<Post> findById(Long id) {
        return repository.findById(id);
    }

    public Post save(Post post) {
        post.setCreatedAt(LocalDate.now());
        return repository.save(post);
    }

    public Post update(Long id, Post post) {

        Post model = repository.findById(id)
                .orElseThrow(() -> new RuntimeException("Post not found"));

        model.setTitle(post.getTitle());
        model.setSubtitle(post.getSubtitle());
        model.setAuthor(post.getAuthor());
        model.setContent(post.getContent());

        return repository.save(model);
    }

    public void delete(Long id) {
        repository.deleteById(id);
    }
}

📌 6️⃣ Controller REST
@RestController
@RequestMapping("/api/posts")
@CrossOrigin(origins = "*")
@RequiredArgsConstructor
public class PostController {

    private final PostService service;

    @GetMapping
    public List<Post> list() {
        return service.findAll();
    }

    @GetMapping("/{id}")
    public Post find(@PathVariable Long id) {
        return service.findById(id)
                .orElseThrow(() -> new RuntimeException("Post not found"));
    }

    @PostMapping
    public Post create(@RequestBody Post post) {
        return service.save(post);
    }

    @PutMapping("/{id}")
    public Post update(@PathVariable Long id, @RequestBody Post post) {
        return service.update(id, post);
    }

    @DeleteMapping("/{id}")
    public void delete(@PathVariable Long id) {
        service.delete(id);
    }
}

📌 7️⃣ Banco de Dados H2

application.properties

spring.datasource.url=jdbc:h2:mem:blogdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.h2.console.enabled=true
spring.jpa.hibernate.ddl-auto=create


Acessos:

Console DB:
http://localhost:8080/h2-console

JDBC URL:
jdbc:h2:mem:blogdb

🔷 PARTE 2 – FRONTEND ANGULAR (LIGADO AO JAVA)
📌 1️⃣ Criando Projeto
ng new blog-angular --routing --style=scss
cd blog-angular

📌 2️⃣ Criar Modelo Post
export interface Post {
  id?: number;
  title: string;
  subtitle: string;
  content: string;
  author: string;
  createdAt: string;
}

📌 3️⃣ Criando serviço Angular para API Java
ng g s core/services/post


post.service.ts:

@Injectable({ providedIn: 'root' })
export class PostService {

  private apiUrl = "http://localhost:8080/api/posts";

  constructor(private http: HttpClient) {}

  getAll() {
    return this.http.get<Post[]>(this.apiUrl);
  }

  getById(id: number) {
    return this.http.get<Post>(`${this.apiUrl}/${id}`);
  }

  add(post: Post) {
    return this.http.post(this.apiUrl, post);
  }

  update(post: Post) {
    return this.http.put(`${this.apiUrl}/${post.id}`, post);
  }

  remove(id: number) {
    return this.http.delete(`${this.apiUrl}/${id}`);
  }
}

🔷 LISTANDO POSTS NO ANGULAR
📌 1️⃣ Criar componente
ng g component features/list-posts

list-posts.component.ts:
posts: Post[] = [];

constructor(private postService: PostService) {}

ngOnInit(): void {

    this.postService.getAll()
      .subscribe(res => this.posts = res);
}

list-posts.component.html:
<h1>Posts do Blog</h1>

<div *ngFor="let post of posts" class="card">

  <h2>{{ post.title }}</h2>
  <small>{{ post.subtitle }}</small>

  <p>{{ post.content | slice:0:120 }}...</p>

  <a [routerLink]="['/post', post.id]">Ler mais</a>

</div>

🔷 DETALHES DO POST
ng g component features/post-details

🔷 CONCLUSÃO

Com esse projeto você entrega um blog completo com:

✔ Backend Java Spring Boot e CRUD
✔ Banco H2 automático
✔ API REST estruturada
✔ Angular consumindo backend
✔ Arquitetura moderna
✔ Código profissional para Avanade
