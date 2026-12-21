
This is my entire app - backend and frontend.

Backend:
```java
@RestController
@RequestMapping("/api/auth")
public class AuthController {
    // Beans that Spring will automatically inject:
    //  - userRepository - used to work with user data in the database. Defined in the `UserRepository`.
    //  - passwordEncoder - used to encode a password. Defined in the `SecurityConfig`.
    //  - authenticationManager - used to authenticate a user using provided credentials. Defined in the `SecurityConfig`.
    //  - jwtService - used to generate and parse JWT tokens. Defined in the `JwtService`.
    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;
    private final AuthenticationManager authenticationManager;
    private final JwtService jwtService;

    private static final Logger log =
        LoggerFactory.getLogger(AuthController.class);

    public AuthController(
        UserRepository userRepository,
        PasswordEncoder passwordEncoder,
        AuthenticationManager authenticationManager,
        JwtService jwtService
    ) {
        log.trace("Initializing AuthController");

        this.userRepository = userRepository;
        this.passwordEncoder = passwordEncoder;
        this.authenticationManager = authenticationManager;
        this.jwtService = jwtService;
    }

    @PostMapping("/register")
    @ResponseStatus(HttpStatus.CREATED)
    public AuthDtos.AuthResponse register(@Valid @RequestBody AuthDtos.RegisterRequest request) {
        String email = normalizeEmail(request.email());

        log.debug("Checking whether user already exists: {}", email);

        // Check whether a user with the provided email already exists in the database
        if (userRepository.existsByEmail(email)) {
            // throw new ResponseStatusException(HttpStatus.CONFLICT, "Email is already registered");
            throw new ResourceConflictException("Email is already registered");
        }

        log.debug("Encoding password for new user");

        // Save the new user in the database with an encoded password
        AppUser user = userRepository.save(
            new AppUser(email, passwordEncoder.encode(request.password()))
        );

        log.debug("User successfully saved: userId={}", user.getId());

        // Return a response containing user's email and a new generated token
        AuthDtos.AuthResponse response = authResponse(user);

        log.info("User successfully registered: userId={}, email={}",
            user.getId(), user.getEmail());

        return response;
    }

    @PostMapping("/login")
    public AuthDtos.AuthResponse login(@Valid @RequestBody AuthDtos.LoginRequest request) {        
        String email = normalizeEmail(request.email());

        log.debug("Authenticating user: {}", email);

        Authentication authentication = authenticationManager.authenticate(
            new UsernamePasswordAuthenticationToken(email, request.password())
        );

        log.debug("Authentication successful: {}", authentication.getName());
        log.debug("Retrieving authenticated user from database");

        AppUser user = userRepository
            .findByEmail(authentication.getName())
            .orElseThrow(() -> new ResourceNotFoundException("User not found"));

        log.debug("Authenticated user retrieved: userId={}", user.getId());

        AuthDtos.AuthResponse response = authResponse(user);

        log.info("User successfully logged in: userId={}, email={}",
            user.getId(), user.getEmail());

        return response;
    }

    private AuthDtos.AuthResponse authResponse(AppUser user) {
        log.debug("Generating JWT for userId={}", user.getId());

        String token = jwtService.generateToken(
            user.getId(),
            user.getEmail()
        );

        log.debug("JWT successfully generated for userId={}", user.getId());

        return new AuthDtos.AuthResponse(
            token,
            "Bearer",
            user.getEmail()
        );
    }

    private String normalizeEmail(String email) {
        log.trace("Entering normalizeEmail");

        return email.trim().toLowerCase();
    }
}


public final class AuthDtos {
    private AuthDtos() {}

    public record RegisterRequest(
            @NotBlank @Email @Size(max = 254) String email,
            @NotBlank @Size(min = 1, max = 72) String password
    ) {}

    public record LoginRequest(
            @NotBlank @Email String email,
            @NotBlank String password
    ) {}

    public record AuthResponse(String token, String tokenType, String email) {}
}


public record ApiError(
    int status,
    String error,
    String message,
    String path
) {}


@RestControllerAdvice
public class GlobalExceptionHandler {

    private static final Logger log =
        LoggerFactory.getLogger(GlobalExceptionHandler.class);

    // 404 - Resource not found - e.g. a task
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ApiError> handleNotFound(
            ResourceNotFoundException exception,
            HttpServletRequest request
    ) {
        log.trace("Entering handleNotFound");

        log.warn("Resource not found: {} {} - {}",
            request.getMethod(),
            request.getRequestURI(),
            exception.getMessage()
        );

        return buildError(
            HttpStatus.NOT_FOUND,
            exception.getMessage(),
            request
        );
    }

    // 409 - Conflict - e.g. email already registered
    @ExceptionHandler(ResourceConflictException.class)
    public ResponseEntity<ApiError> handleConflict(
            ResourceConflictException exception,
            HttpServletRequest request
    ) {
        log.trace("Entering handleConflict");

        log.warn("Resource conflict: {} {} - {}",
            request.getMethod(),
            request.getRequestURI(),
            exception.getMessage()
        );

        return buildError(
            HttpStatus.CONFLICT,
            exception.getMessage(),
            request
        );
    }

    // 400 - Invalid request body (e.g. @Valid validation errors (invalid parameters for a controller's route))
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiError> handleValidation(
            MethodArgumentNotValidException exception,
            HttpServletRequest request
    ) {
        log.trace("Entering handleValidation");

        String message = exception.getBindingResult()
            .getFieldErrors()
            .stream()
            .map(error -> error.getField() + ": " + error.getDefaultMessage())
            .distinct()
            .collect(Collectors.joining("; "));

        message = message.isBlank()
            ? "Invalid request parameters"
            : message;

        log.warn("Request validation failed: {} {} - {}",
            request.getMethod(),
            request.getRequestURI(),
            message
        );

        return buildError(
            HttpStatus.BAD_REQUEST,
            message.isBlank() ? "Invalid request parameters" : message,
            request
        );
    }

    // 400 - Invalid parameter type (e.g. /api/tasks/abc instead of /api/tasks/123)
    @ExceptionHandler(MethodArgumentTypeMismatchException.class)
    public ResponseEntity<ApiError> handleTypeMismatch(
            MethodArgumentTypeMismatchException exception,
            HttpServletRequest request
    ) {
        log.trace("Entering handleTypeMismatch");

        log.warn("Invalid parameter type: {} {} - parameter: {}",
            request.getMethod(),
            request.getRequestURI(),
            exception.getName()
        );

        return buildError(
            HttpStatus.BAD_REQUEST,
            "Invalid value for parameter: " + exception.getName(),
            request
        );
    }

    // 400 - Invalid JSON or request body
    @ExceptionHandler(HttpMessageNotReadableException.class)
    public ResponseEntity<ApiError> handleUnreadableBody(
            HttpMessageNotReadableException exception,
            HttpServletRequest request
    ) {
        log.trace("Entering handleUnreadableBody");

        log.warn("Unreadable request body: {} {} - {}",
            request.getMethod(),
            request.getRequestURI(),
            exception.getMessage()
        );

        return buildError(
            HttpStatus.BAD_REQUEST,
            "Invalid or missing request body",
            request
        );
    }

    // 400 - Missing required query parameter
    @ExceptionHandler(MissingServletRequestParameterException.class)
    public ResponseEntity<ApiError> handleMissingParameter(
            MissingServletRequestParameterException exception,
            HttpServletRequest request
    ) {
        log.trace("Entering handleMissingParameter");

        log.warn("Missing request parameter: {} {} - parameter: {}",
            request.getMethod(),
            request.getRequestURI(),
            exception.getParameterName()
        );

        return buildError(
            HttpStatus.BAD_REQUEST,
            "Missing required parameter: " + exception.getParameterName(),
            request
        );
    }

    // 401 - Invalid login credentials
    @ExceptionHandler(BadCredentialsException.class)
    public ResponseEntity<ApiError> handleBadCredentials(
            BadCredentialsException exception,
            HttpServletRequest request
    ) {
        log.trace("Entering handleBadCredentials");

        log.warn("Authentication failed. nvalid email or password: {} {}",
            request.getMethod(),
            request.getRequestURI()
        );

        return buildError(
            HttpStatus.UNAUTHORIZED,
            "Invalid email or password",
            request
        );
    }

    // 500 - Database errors
    @ExceptionHandler(DataAccessException.class)
    public ResponseEntity<ApiError> handleDatabaseError(
            DataAccessException exception,
            HttpServletRequest request
    ) {
        log.trace("Entering handleDatabaseError");

        log.error("Database operation failed: {} {}",
            request.getMethod(),
            request.getRequestURI(),
            exception
        );

        return buildError(
            HttpStatus.INTERNAL_SERVER_ERROR,
            "A database error occurred",
            request
        );
    }

    // 500 - Any unexpected application error
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiError> handleUnexpectedError(
            Exception exception,
            HttpServletRequest request
    ) {
        log.trace("Entering handleUnexpectedError");

        log.error("Unexpected application error: {} {}",
            request.getMethod(),
            request.getRequestURI(),
            exception
        );

        return buildError(
            HttpStatus.INTERNAL_SERVER_ERROR,
            "An unexpected error occurred",
            request
        );
    }

    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<ApiError> handleIllegalArgument(
            IllegalArgumentException exception,
            HttpServletRequest request
    ) {
        log.trace("Entering handleIllegalArgument");

        log.warn("Illegal argument: {} {} - {}",
            request.getMethod(),
            request.getRequestURI(),
            exception.getMessage()
        );

        return buildError(
            HttpStatus.BAD_REQUEST,
            exception.getMessage(),
            request
        );
    }

    private ResponseEntity<ApiError> buildError(
            HttpStatus status,
            String message,
            HttpServletRequest request
    ) {
        log.trace("Entering buildError");

        log.debug("Building error response: status={}, path={}, message={}",
            status.value(),
            request.getRequestURI(),
            message
        );

        ApiError error = new ApiError(
            status.value(),
            status.getReasonPhrase(),
            message,
            request.getRequestURI()
        );

        return ResponseEntity.status(status).body(error);
    }
}
```

`ResourceConflictException`
```java
public class ResourceConflictException extends RuntimeException {
    // an operation conflicts with existing data, such as registering an already registered email
    public ResourceConflictException(String message) {
        super(message);
    }
}
```

`ResourceNotFoundException`
```java
public class ResourceNotFoundException extends RuntimeException {
    // a requested resource doesn't exist, e.g. a task
    public ResourceNotFoundException(String message) {
        super(message);
    }
}
```

`ApiAccessDeniedHandler`
```java
@Component
public class ApiAccessDeniedHandler implements AccessDeniedHandler {
    // Class for handling authentication failures. It is used in:
    //  - the `SecurityConfig` class, the `securityFilterChain` method.
    //  - the `JwtAuthenticationFilter` class, `doFilterInternal` method
    // It sets up the response status and body.

    // objectMapper is used to convert Java objects into JSON and vice versa
    private final ObjectMapper objectMapper;

    private static final Logger log =
        LoggerFactory.getLogger(ApiAccessDeniedHandler.class);

    public ApiAccessDeniedHandler(ObjectMapper objectMapper) {
        log.trace("Initializing ApiAccessDeniedHandler");

        this.objectMapper = objectMapper;
    }

    @Override
    public void handle(
        HttpServletRequest request,
        HttpServletResponse response,
        AccessDeniedException exception
    ) throws IOException {

        // Method for handling authorization failures

        log.trace("Entering ApiAccessDeniedHandler.handle");

        log.warn("Access denied: {} {} - {}",
            request.getMethod(),
            request.getRequestURI(),
            exception.getMessage()
        );

        ApiError error = new ApiError(
            403,
            "Forbidden",
            "You do not have permission to access this resource",
            request.getRequestURI()
        );

        log.debug("Setting HTTP response status to 403, content type to JSON and writing error message to the body");
        response.setStatus(HttpServletResponse.SC_FORBIDDEN);       // set the status of the HTTP response
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);  // set the content type of the HTTP response

        // Write the error to the body of the HTTP response (convert `error` into JSON using the `objectMapper`).
        // Body is the output stream attached to the `response`.
        objectMapper.writeValue(response.getOutputStream(), error); 
    }
}
```

```java
@Component
public class ApiAuthenticationEntryPoint implements AuthenticationEntryPoint {
    // Class for handling authentication failures. It is used in:
    //  - the `SecurityConfig` class, the `securityFilterChain` method.
    //  - the `JwtAuthenticationFilter` class, `doFilterInternal` method
    // It sets up the response status and body.

    // objectMapper is used to convert Java objects into JSON and vice versa
    private final ObjectMapper objectMapper;

    private static final Logger log =
        LoggerFactory.getLogger(ApiAccessDeniedHandler.class);

    public ApiAuthenticationEntryPoint(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper;
    }

    @Override
    public void commence(
            HttpServletRequest request,
            HttpServletResponse response,
            AuthenticationException exception
    ) throws IOException {

        // Method for handling authentication failures

        log.trace("Entering ApiAuthenticationEntryPoint.handle");

        log.warn("Unauthorized: {} {} - {}",
            request.getMethod(),
            request.getRequestURI(),
            exception.getMessage()
        );

        ApiError error = new ApiError(
            401,
            "Unauthorized",
            "Authentication is required or invalid",
            request.getRequestURI()
        );

        log.debug("Setting HTTP response status to 403, content type to JSON and writing error message to the body");
        response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);    // set the status of the HTTP response
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);  // set the content type of the HTTP response

        // Write the error to the body of the HTTP response (convert `error` into JSON using the `objectMapper`).
        // Body is the output stream attached to the `response`.
        objectMapper.writeValue(response.getOutputStream(), error); 
    }
}

public record AuthenticatedUser(Long id, String email) {}

@Service
public class CustomUserDetailsService implements UserDetailsService {
    private final UserRepository userRepository;

    private static final Logger log =
        LoggerFactory.getLogger(ApiAccessDeniedHandler.class);

    public CustomUserDetailsService(UserRepository userRepository) {
        log.trace("Initializing CustomUserDetailsService.");

        this.userRepository = userRepository;
    }

    @Override
    public UserDetails loadUserByUsername(String email) throws UsernameNotFoundException {
        log.debug("Loading user details for email: {}", email);

        var user = userRepository.findByEmail(email)
            .orElseThrow(() -> new UsernameNotFoundException("User not found"));

        log.debug("User details successfully loaded for email: {}", email);

        return User.withUsername(user.getEmail())
            .password(user.getPasswordHash())
            .authorities("USER")
            .build();
    }
}

@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {
    // jwtService will be used for parsing and validating the JWT token
    private final JwtService jwtService;
    // exception handling class
    private final AuthenticationEntryPoint authenticationEntryPoint;

    private static final Logger log =
        LoggerFactory.getLogger(ApiAccessDeniedHandler.class);


    public JwtAuthenticationFilter(
        JwtService jwtService,
        AuthenticationEntryPoint authenticationEntryPoint
    ) {
        log.trace("Initializing JwtAuthenticationFilter.");

        this.jwtService = jwtService;
        this.authenticationEntryPoint = authenticationEntryPoint;
    }

    @Override
    protected void doFilterInternal(
        HttpServletRequest request,
        HttpServletResponse response,
        FilterChain filterChain
    ) throws ServletException, IOException {

        String requestUri = request.getRequestURI();

        log.debug("Processing request through JWT filter: {} {}", 
            request.getMethod(), requestUri);

        String header = request.getHeader("Authorization");

        // Check whether there is a token provided
        if (header != null && header.startsWith("Bearer ")) {
            log.debug("Bearer token found in Authorization header");

            String token = header.substring(7);
            try {
                // verify the token, check whether it expired, and extract its claims (data)
                Claims claims = jwtService.parseClaims(token);
                String email = claims.getSubject();
                Long userId = claims.get("userId", Number.class).longValue();

                log.debug("JWT validated successfully for user ID: {}, email: {}", 
                    userId, email);

                // Create an object representing an authenticated user given by the AuthenticatedUser(userId, email)
                var authentication = new UsernamePasswordAuthenticationToken(
                    new AuthenticatedUser(userId, email),
                    null,
                    AuthorityUtils.NO_AUTHORITIES
                );

                // save in the Security Context an UsernamePasswordAuthenticationToken object that represents
                // an authenticated user (this will allow to use @AuthenticationPrincipal in routes in the REST controllers (e.g. TaskController))
                SecurityContextHolder.getContext().setAuthentication(authentication);

                log.debug("Authentication set in SecurityContext for user ID: {}", userId);
            } catch (Exception exception) {
                // exception can be about an invalid or expired token, invalid signature, missing or invalid claims.

                // This filter will be used before the `ExceptionTranslationFilter` one (which is set up in the `securityFilterChain` > `http.exceptionHandling`) 
                // so its exception will not be handled by the `ExceptionTranslationFilter`.

                log.warn("JWT validation failed for request {} {}: {}",
                    request.getMethod(), requestUri, exception.getMessage());

                SecurityContextHolder.clearContext();
                // response.sendError(HttpServletResponse.SC_UNAUTHORIZED, "Invalid or expired token");
                
                // handle the exception (update the HTTP response)
                authenticationEntryPoint.commence(
                    request,
                    response,
                    new BadCredentialsException("Invalid or expired token")
                );

                log.debug("Unauthorized response sent for request: {}", requestUri);

                return;
            }
        } else {
            log.debug("No Bearer token provided for request: {}", requestUri);
        }

        // continue executing the remaining filters in the security filter chain
        filterChain.doFilter(request, response);

        log.debug("JWT filter completed for request: {} (HTTP status: {})",
            requestUri, response.getStatus());
    }
}

@Service
public class JwtService {
    private final Key signingKey;
    private final long expirationMs;

    private static final Logger log =
        LoggerFactory.getLogger(ApiAccessDeniedHandler.class);

    public JwtService(
        @Value("${app.jwt.secret}") String secret,
        @Value("${app.jwt.expiration-ms}") long expirationMs
    ) {
        log.trace("Initializing JwtService.");

        this.signingKey = Keys.hmacShaKeyFor(Decoders.BASE64.decode(secret));
        this.expirationMs = expirationMs;
    }

    // Generate a JWT token
    public String generateToken(Long userId, String email) {
        log.debug("Generating JWT token for user ID: {}, email: {}", userId, email);

        Date now = new Date();
        String token = Jwts.builder()
                .subject(email)
                .claim("userId", userId)
                .issuedAt(now)
                .expiration(new Date(now.getTime() + expirationMs))
                .signWith(signingKey)
                .compact();

        log.debug("JWT token successfully generated for user ID: {}", userId);

        return token;
    }

    // Parse and validate the token (extract claims (data) from it, check whether it expired)
    public Claims parseClaims(String token) {
        log.debug("Parsing and validating JWT token");

        Claims claims = Jwts.parser()
            .verifyWith((javax.crypto.SecretKey) signingKey)
            .build()
            .parseSignedClaims(token)
            .getPayload();

        log.debug("JWT token successfully validated for subject: {}", claims.getSubject());

        return claims;
    }
}

@Configuration
public class SecurityConfig {

    private static final Logger log =
        LoggerFactory.getLogger(ApiAccessDeniedHandler.class);

    // securityFilterChain specifies how to process each HTTP request
    @Bean
    SecurityFilterChain securityFilterChain(
        HttpSecurity http,
        JwtAuthenticationFilter jwtFilter,
        AuthenticationEntryPoint authenticationEntryPoint,
        AccessDeniedHandler accessDeniedHandler
    ) throws Exception {
        return http
            .csrf(csrf -> csrf.disable())
            .cors(cors -> {})
            // don't create a session (we will use JWT token for authentication)
            .sessionManagement(session ->
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS)
            )
            .authorizeHttpRequests(auth -> auth
                // Login and registration endpoints doesn't require authentication
                .requestMatchers("/api/auth/**", "/h2-console/**")
                .permitAll()
                // all other endpoints require authentication
                .anyRequest()
                .authenticated()
            )
            // use ApiAuthenticationEntryPoint and ApiAccessDeniedHandler classes for handling exceptions in the `ExceptionTranslationFilter` 
            // filter:
            //  - authenticationEntryPoint - handles requests without JWT that requires authentication
            //  - accessDeniedHandler - handles situations when an authenticated user (with a JWT token) doesn't have sufficient 
            //      permissions to perform some operation
            .exceptionHandling(exception -> exception
                .authenticationEntryPoint(authenticationEntryPoint)
                .accessDeniedHandler(accessDeniedHandler)
            )
            .headers(headers -> headers.frameOptions(frame -> frame.sameOrigin()))
            // Use the jwtFilter before UsernamePasswordAuthenticationFilter 
            // UsernamePasswordAuthenticationFilter will not be used in this app
            .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)
            .build();
    }

    // PasswordEncoder will be used in the AuthController: 
    //  - automatically by the `authenticationManager.authenticate` function in the login route  to compare provided 
    //      password with the one stored in the database.
    //  - in the register route to encode the provided password before saving it in the database
    @Bean
    PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    // Get authenticationManager that will be used for authentication in the login route in the AuthController
    @Bean
    AuthenticationManager authenticationManager(
        AuthenticationConfiguration configuration
    ) throws Exception {
        return configuration.getAuthenticationManager();
    }

    @Bean
    CorsConfigurationSource corsConfigurationSource(
        @Value("${app.cors.allowed-origin}") String allowedOrigin
    ) {
        log.info("Configuring CORS for allowed origin: {}", allowedOrigin);

        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of(allowedOrigin));
        config.setAllowedMethods(List.of("GET", "POST", "PATCH", "DELETE", "OPTIONS"));
        config.setAllowedHeaders(List.of("Authorization", "Content-Type"));
        config.setExposedHeaders(List.of("Authorization"));
        config.setAllowCredentials(false);

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", config);

        log.debug("CORS configuration registered for all endpoints");
        
        return source;
    }
}

@Entity
@Table(name = "tasks")
public class Task {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 200)
    private String title;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 30)
    private TaskStatus status;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "user_id", nullable = false)
    private AppUser user;

    protected Task() {}

    public Task(String title, TaskStatus status, AppUser user) {
        this.title = title;
        this.status = status;
        this.user = user;
    }

    public Long getId() { return id; }
    public String getTitle() { return title; }
    public TaskStatus getStatus() { return status; }
    public AppUser getUser() { return user; }

    public void changeStatus(TaskStatus status) {
        this.status = status;
    }
}


@RestController
@RequestMapping("/api/tasks")
public class TaskController {
    private final TaskService taskService;

    private static final Logger log =
        LoggerFactory.getLogger(TaskController.class);

    public TaskController(TaskService taskService) {
        log.trace("Initializing JwtAuthenticationFilter.");

        this.taskService = taskService;
    }

    // GET /api/tasks
    @GetMapping
    public List<TaskDtos.TaskResponse> getTasks(
            @AuthenticationPrincipal AuthenticatedUser currentUser
    ) {
        log.trace("Entering getTasks() route in the TaskController");

        return taskService.getTasks(currentUser);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public TaskDtos.TaskResponse createTask(
            @Valid @RequestBody TaskDtos.CreateTaskRequest request, // A DTO containing data sent by the frontend in the HTTP request body
            @AuthenticationPrincipal AuthenticatedUser currentUser
    ) {
        log.trace("Entering createTask() route in the TaskController");

        return taskService.createTask(request, currentUser);
    }

    // PATCH /api/tasks/{id}
    @PatchMapping("/{id}")
    public TaskDtos.TaskResponse updateStatus(
            @PathVariable Long id,
            @Valid @RequestBody TaskDtos.UpdateTaskStatusRequest request,
            @AuthenticationPrincipal AuthenticatedUser currentUser
    ) {
        log.trace("Entering updateStatus() route in the TaskController");

        return taskService.updateStatus(id, request, currentUser);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deleteTask(
            @PathVariable Long id,
            @AuthenticationPrincipal AuthenticatedUser currentUser
    ) {
        log.trace("Entering deleteTask() route in the TaskController");

        taskService.deleteTask(id, currentUser);
    }
}


public final class TaskDtos {
    private TaskDtos() {}

    public record CreateTaskRequest(
        @NotBlank @Size(max = 200) String title
    ) {}

    public record UpdateTaskStatusRequest(TaskStatus status) {}

    public record TaskResponse(Long id, String title, TaskStatus status) {
        public static TaskResponse from(Task task) {
            return new TaskResponse(task.getId(), task.getTitle(), task.getStatus());
        }
    }
}


public interface TaskRepository extends JpaRepository<Task, Long> {
    List<Task> findAllByUserIdOrderByIdAsc(Long userId);
    Optional<Task> findByIdAndUserId(Long id, Long userId);
}


@Service
public class TaskService {
    private final TaskRepository taskRepository;
    private final UserRepository userRepository;

    private static final Logger log =
        LoggerFactory.getLogger(TaskService.class);

    private final ObjectMapper objectMapper;

    public TaskService(
        TaskRepository taskRepository, 
        UserRepository userRepository,
        ObjectMapper objectMapper
    ) {
        log.trace("Initializing TaskService.");

        this.taskRepository = taskRepository;
        this.userRepository = userRepository;
        this.objectMapper = objectMapper;
    }

    @Transactional(readOnly = true)
    public List<TaskDtos.TaskResponse> getTasks(AuthenticatedUser currentUser) {
        log.trace("Entering TaskService.getTasks()");
        log.debug("Fetching tasks for user ID: {}", currentUser.id());

        List<TaskDtos.TaskResponse> tasks = taskRepository
            .findAllByUserIdOrderByIdAsc(currentUser.id())
            .stream()
            .map(TaskDtos.TaskResponse::from)
            .toList();

        try {
            log.debug("Successfully fetched {} tasks for user ID {}: \n {}",
                tasks.size(), 
                currentUser.id(), 
                objectMapper.writeValueAsString(tasks));
        } catch (JsonProcessingException exception) {
            log.debug("Successfully fetched {} tasks for user ID {}",
                tasks.size(), 
                currentUser.id());
        }

        return tasks;
    }

    @Transactional
    public TaskDtos.TaskResponse createTask(
        TaskDtos.CreateTaskRequest request,
        AuthenticatedUser currentUser
    ) {
        log.trace("Entering TaskService.createTask()");
        log.debug("Creating task for user ID: {}", currentUser.id());

        var user = userRepository.findById(currentUser.id())
            .orElseThrow(() -> {
                log.warn("Cannot create task: user ID {} not found", currentUser.id());
                return new ResourceNotFoundException("User not found");
            });

        Task task = new Task(request.title().trim(), TaskStatus.todo, user);

        Task savedTask = taskRepository.save(task);

        try {
            log.debug("Successfully created task ID {} for user ID {}: \n {}",
                savedTask.getId(), 
                currentUser.id(),
                objectMapper.writeValueAsString(task));
        } catch (JsonProcessingException exception) {
            log.debug("Successfully created task ID {} for user ID {}",
                savedTask.getId(), 
                currentUser.id());
        }
        
        return TaskDtos.TaskResponse.from(savedTask);
    }

    @Transactional
    public TaskDtos.TaskResponse updateStatus(
        Long taskId,
        TaskDtos.UpdateTaskStatusRequest request,
        AuthenticatedUser currentUser
    ) {
        log.trace("Entering TaskService.updateStatus()");
        log.debug("Updating status of task ID: {} for user ID: {}",
            taskId, currentUser.id());

        if (request.status() == null) {
            log.warn("Cannot update task ID {}: status is null", taskId);
            throw new IllegalArgumentException("Status is required");
        }

        Task task = findOwnedTask(taskId, currentUser.id());

        task.changeStatus(request.status());

        log.debug("Successfully updated status of task ID {} to {}",
            taskId, request.status());

        return TaskDtos.TaskResponse.from(task);
    }

    @Transactional
    public void deleteTask(Long taskId, AuthenticatedUser currentUser) {
        log.trace("Entering TaskService.deleteTask()");

        log.debug("Deleting task ID: {} for user ID: {}",
            taskId, currentUser.id());

        Task task = findOwnedTask(taskId, currentUser.id());

        taskRepository.delete(task);

        log.debug("Successfully deleted task ID: {} for user ID: {}",
            taskId, currentUser.id());
    }

    private Task findOwnedTask(Long taskId, Long userId) {
        log.trace("Entering TaskService.findOwnedTask()");

        log.debug("Finding task ID: {} belonging to user ID: {}",
            taskId, userId);

        return taskRepository.findByIdAndUserId(taskId, userId)
            .orElseThrow(() -> {
                log.warn("Task ID {} not found for user ID: {}", taskId, userId);
                return new ResourceNotFoundException("Task not found");
            });
    }
}


public enum TaskStatus {
    todo,
    in_progress,
    done
}


@Entity
@Table(name = "app_users")
public class AppUser {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 254)
    private String email;

    @Column(nullable = false)
    private String passwordHash;

    protected AppUser() {}

    public AppUser(String email, String passwordHash) {
        this.email = email;
        this.passwordHash = passwordHash;
    }

    public Long getId() { return id; }
    public String getEmail() { return email; }
    public String getPasswordHash() { return passwordHash; }
}


public interface UserRepository extends JpaRepository<AppUser, Long> {
    Optional<AppUser> findByEmail(String email);
    boolean existsByEmail(String email);
}
```


Frontend:
```typescript
interface LoginProps {
    onLogin: (email: string, password: string) => Promise<void>; // function for logging in
    onSwitchToRegister: () => void;
}


function Login({ onLogin, onSwitchToRegister }: LoginProps) {
    const [email, setEmail] = useState("");
    const [password, setPassword] = useState("");
    const [error, setError] = useState("");
    const [loading, setLoading] = useState(false);

    
    function handleApiError(error: unknown) {
        if (error instanceof ApiError) {
            if (error.status === 401) {
                setError(`Invalid credentials. ${error.message}`);
            } else if (error.status === 403) {
                setError(`You don't have permission to perform this action. ${error.message}`);
            } else if (error.status && error.status >= 500) {
                setError(`Server error. Please try again later. ${error.message}`);
            } else {
                setError(error.message);
            }
        } else if (error instanceof Error) {
            setError(error.message);
        } else {
            setError("An unexpected error occurred.");
        }
    }

    async function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
        // Function for logging in when submitting an email and a password
        event.preventDefault();

        setError("");
        setLoading(true);

        try {
            await onLogin(email.trim(), password);
        } catch (error) {
            handleApiError(error)
        } finally {
            setLoading(false);
        }
    }

    return (
        <div className="login-container">
            <h1>To-Do App</h1>

            <form onSubmit={handleSubmit}>
                {/* Input for providing an email */}
                <input
                    type="email"
                    placeholder="Email"
                    value={email}
                    // Set up a value of the "email" state
                    onChange={(event) => setEmail(event.target.value)}
                    required
                />

                {/* Input for providing a password */}
                <input
                    type="password"
                    placeholder="Password"
                    value={password}
                    // Set up a value of the "password" state
                    onChange={(event) => setPassword(event.target.value)}
                    required
                />

                <button type="submit" disabled={loading}>
                    {loading ? "Logging in..." : "Login"}
                </button>
            </form>

            <p>
                Don't have an account?{" "}
                <button type="button" onClick={onSwitchToRegister}>
                    Register
                </button>
            </p>

            {error && <p className="error">{error}</p>}
        </div>
    );
}


interface RegisterProps {
    onRegister: (email: string, password: string) => Promise<void>;
    onSwitchToLogin: () => void;
}

function Register({ onRegister, onSwitchToLogin }: RegisterProps) {
    const [email, setEmail] = useState("");
    const [password, setPassword] = useState("");
    const [confirmPassword, setConfirmPassword] = useState("");
    const [error, setError] = useState("");
    const [loading, setLoading] = useState(false);

    function handleApiError(error: unknown) {
        if (error instanceof ApiError) {
            if (error.status === 409) {
                setError(`Email is already registered. ${error.message}`);
            } else if (error.status === 403) {
                setError(`You don't have permission to perform this action. ${error.message}`);
            } else if (error.status && error.status >= 500) {
                setError(`Server error. Please try again later. ${error.message}`);
            } else {
                setError(error.message);
            }
        } else if (error instanceof Error) {
            setError(error.message);
        } else {
            setError("An unexpected error occurred.");
        }
    }

    async function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
        event.preventDefault();

        setError("");

        if (password !== confirmPassword) {
            setError("Passwords do not match.");
            return;
        }

        setLoading(true);

        try {
            await onRegister(email, password);
        } catch (error) {
            handleApiError(error);
        } finally {
            setLoading(false);
        }
    }

    return (
        <div className="auth-container">
            <h1>Create an account</h1>

            <form onSubmit={handleSubmit}>
                <div>
                    <label htmlFor="email">Email</label>
                    <input
                        id="email"
                        type="email"
                        value={email}
                        onChange={(event) => setEmail(event.target.value)}
                        required
                    />
                </div>

                <div>
                    <label htmlFor="password">Password</label>
                    <input
                        id="password"
                        type="password"
                        value={password}
                        onChange={(event) => setPassword(event.target.value)}
                        required
                    />
                </div>

                <div>
                    <label htmlFor="confirmPassword">Confirm password</label>
                    <input
                        id="confirmPassword"
                        type="password"
                        value={confirmPassword}
                        onChange={(event) => setConfirmPassword(event.target.value)}
                        required
                    />
                </div>

                {error && <p className="error">{error}</p>}

                <button type="submit" disabled={loading}>
                    {loading ? "Registering..." : "Register"}
                </button>
            </form>

            <p>
                Already have an account?{" "}
                <button type="button" onClick={onSwitchToLogin}>
                    Login
                </button>
            </p>
        </div>
    );
}


interface TaskItemProps {
    task: Task;
    onStatusChange: (                           // function for setting up a task's status
        id: number,
        status: Task["status"]
    ) => Promise<void>;                         
    onRemove: (id: number) => Promise<void>;    // function for removing a task 
}

function TaskItem({
    task,
    onStatusChange,
    onRemove
}: TaskItemProps) {
    return (
        <div className="task-item">
            <span>{task.title}</span>

            {/* Option for changing a status of a task */}
            <select
                value={task.status}
                // Set up as a new status, the value of the selected option
                onChange={(event) =>
                    onStatusChange(
                        task.id,
                        event.target.value as Task["status"] // value of the selected option
                    )
                }
            >
                <option value="todo">To do</option>
                <option value="in_progress">In progress</option>
                <option value="done">Done</option>
            </select>

            {/* Button for removing an item from the list */}
            <button onClick={() => onRemove(task.id)}>
                Remove
            </button>
        </div>
    );
}


interface TaskListProps {
    tasks: Task[];
    onAdd: (task_title: string) => Promise<void>;                       // function for adding a task to the list
    onRemove: (id: number) => Promise<void>;                            // function for removing a task
    onStatusChange: (id: number, status: TaskStatus) => Promise<void>;  // function for changing up a task's status
}

function TaskList({
    tasks,
    onAdd,
    onRemove,
    onStatusChange
}: TaskListProps) {
    // state with a name of a new created task
    const [newTask, setNewTask] = useState("");
    const [error, setError] = useState("");

    async function handleAdd() {
        // Execute the onAdd function that will add a task to the list
        if (!newTask.trim()) return;

        setError("");

        onAdd(newTask.trim())
            .then(() => setNewTask(""))
            .catch(error => {
                setError(
                    error instanceof Error ? error.message : "Failed to add task"
                );
            });
    }

    return (
        <div className="task-list">
            <h2>My Tasks</h2>

            {/* Adding a new task */}
            <div className="add-task">
                {/* Input for a task name */}
                <input
                    type="text"
                    placeholder="Enter a task..."
                    value={newTask}
                    // Set up the entered value as the value of the "newTask" state
                    onChange={(event) => setNewTask(event.target.value)}
                />

                {/* Button for adding a task */}
                <button onClick={handleAdd}>
                    Add task
                </button>
            </div>

            {error && <p className="error">{error}</p>}

            {/* list all the task items */}
            <div>
                {tasks.map((task) => (
                    <TaskItem
                        key={task.id}
                        task={task}
                        onRemove={onRemove}
                        onStatusChange={onStatusChange}
                    />
                ))}
            </div>

            {tasks.length === 0 && <p>No tasks yet.</p>}
        </div>
    );
}



const API_URL = import.meta.env.BACKEND_API_URL ?? "http://localhost:8080";

// Custom error class for API errors
export class ApiError extends Error {
    status?: number;
    code?: string;

    constructor(message: string, status?: number, code?: string) {
        super(message);
        this.name = "ApiError";
        this.status = status;
        this.code = code;
    }
}

// Data format of the response of the POST /api/auth/login request
export interface AuthResponse {
    token: string;
    tokenType: string;
    email: string;
}

async function request<T>(
    endpoint: string,
    options: RequestInit = {},
    token?: string
): Promise<T | undefined> {
    // Function for making HTTP requests. Arguments:
    //  - options - can provide different useful properties, e.g. method, headers, body, etc.
    
    logger.trace("Entering request()");
    const method = options.method ?? "GET";
    logger.debug("Preparing HTTP request: {} {}", method, endpoint);

    // Create headers: {
    //      "Content-Type": "application/json",
    //      "Authorization": `Bearer ${token}`,
    //      ...options.headers
    // }
    // Add `options.headers` to the headers if provided (it doesn't have to be provided)
    const headers = new Headers(options.headers);

    headers.set("Content-Type", "application/json");

    if (token) {
        headers.set("Authorization", `Bearer ${token}`);
        logger.trace("Bearer token added to request headers");
    }

    let response: Response;

    // Execute HTTP request
    try {
        logger.debug("Sending HTTP request: {} {}", method, endpoint);

        // Use all the properties from the `options` plus the `headers` (if `options` contains the `headers` property,
        // it will be overwritten by `headers`)
        response = await fetch(`${API_URL}${endpoint}`, {
            ...options,
            headers
        });

        logger.debug("Received HTTP response: {} {} (status: {})",
            method, endpoint, response.status);
    } catch (error) {
        // Fetch does not reject for HTTP errors (400, 500, etc.).
        // It rejects for network errors and other request-level failures.
        if (error instanceof Error && error.name === "AbortError") {
            logger.warn("HTTP request cancelled: {} {}", method, endpoint);

            throw new ApiError("Request was cancelled", undefined, "ABORT_ERR");
        }

        logger.error("Network error during HTTP request: {} {}", method, endpoint, error);

        throw new ApiError(
            "Unable to connect to the server. Check your connection."
        );
    }

    // Parse response body
    logger.trace("Parsing HTTP response body");

    let data: unknown;

    try {
        data = await response.json();

        logger.debug("A sample object from the response data for {} {}:\n{}",
            method, endpoint, JSON.stringify(Array.isArray(data) ? data[0] : data, null, 2));

    } catch (error) {
        logger.warn("Failed to parse response body as JSON for {} {}",
            method, endpoint, error);

        if (response.status === 204) {
            logger.debug("Received HTTP 204 No Content for {} {}", method, endpoint);
            return undefined;
        }

        throw new ApiError(`Invalid JSON response: ${response.status}`);
    }

    // Handle unsuccessful HTTP responses
    if (!response.ok) {
        logger.warn("HTTP request failed: {} {} (status: {})",
            method, endpoint, response.status);

        let message = `HTTP error: ${response.status}`;

        // Try to retrieve an error message from the backend
        if (
            typeof data === "object" &&
            data !== null &&
            "message" in data &&
            typeof data.message === "string"
        ) {
            message = data.message;
            
            logger.debug("Extracted API error message: {}", message);
        } else {
            logger.debug("Didn't manage to extract the API error message from the API response.");
        }

        throw new ApiError(message, response.status);
    }

    // No response body
    if (response.status === 204) {
        logger.info("HTTP request completed successfully: {} {} (204 No Content)",
            method, endpoint);
        return undefined;
    }

    logger.info("HTTP request completed successfully: {} {} (status: {})",
        method, endpoint, response.status);

    return data as Promise<T>;
}

// Authenticate the user and receive a JWT token
export function login(
    email: string,
    password: string
): Promise<AuthResponse | undefined> {
    logger.trace("Entering login()");

    logger.debug("Sending login request for email: {}", email);

    return request<AuthResponse>("/api/auth/login", {
        method: "POST",
        body: JSON.stringify({ email, password })
    });
}

// Register a user
export function register(
    email: string, 
    password: string
): Promise<AuthResponse | undefined> {
    logger.trace("Entering register()");

    logger.debug("Sending registration request for email: {}", email);

    return request<AuthResponse>("/api/auth/register", {
        method: "POST",
        body: JSON.stringify({ email, password }),
    });
}

// Retrieve tasks belonging to the authenticated user
export function getTasks(token: string): Promise<Task[] | undefined> {
    logger.trace("Entering getTasks()");

    logger.debug("Sending request to retrieve authenticated user's tasks");

    return request<Task[]>("/api/tasks", {}, token);
}

// Create a new task
export function createTask(
    title: string,
    token: string
): Promise<Task | undefined> {
    logger.trace("Entering createTask()");

    logger.debug("Sending request to create task with title: {}", title);

    return request<Task>("/api/tasks", {
        method: "POST",
        body: JSON.stringify({ title })
    }, token);
}

// Change task status
export function updateTaskStatus(
    id: number,
    status: TaskStatus,
    token: string
): Promise<Task | undefined> {
    logger.trace("Entering updateTaskStatus()");

    logger.debug("Sending request to update task ID: {} to status: {}",
        id, status);

    return request<Task>(`/api/tasks/${id}`, {
        method: "PATCH",
        body: JSON.stringify({ status })
    }, token);
}

// Delete task
export function deleteTask(
    id: number,
    token: string
): Promise<void | undefined> {
    logger.trace("Entering deleteTask()");

    logger.debug("Sending request to delete task ID: {}", id);

    return request<void>(`/api/tasks/${id}`, {
        method: "DELETE"
    }, token);
}


function App() {
    logger.trace("Entering App()");

    const navigate = useNavigate();

    const [token, setToken] = useState<string | null>(
        () => localStorage.getItem("token") 
    );

    const [tasks, setTasks] = useState<Task[]>([]);
    const [loading, setLoading] = useState(false);
    const [error, setError] = useState("");

    // Centralized API error handling
    function handleApiError(error: unknown) {
        logger.trace("Entering handleApiError()");

        if (error instanceof ApiError) {
            logger.debug("Handling API error. Status: {}, Code: {}, Message: {}",
                error.status, error.code, error.message);

            // Invalid or expired JWT
            if (error.status === 401) {
                localStorage.removeItem("token");
                setToken(null);
                setTasks([]);
                setError("");
                navigate("/login");

            // Authenticated, but insufficient permissions
            } else if (error.status === 403) {
                setError(
                    `You don't have permission to perform this action. ${error.message}`
                );

            // Server-side errors
            } else if (error.status && error.status >= 500) {
                setError(`Server error. Please try again later. ${error.message}`);

            // Network errors and request timeouts
            } else if (error.status === undefined) {
                if (error.code === "ABORT_ERR") {
                    setError("");
                } else {
                    setError(error.message);
                }
                
            // Other HTTP errors (400, 404, 422, etc.)
            } else {
                setError(error.message);
            }
            
        } else {
            const message = error instanceof Error
                ? error.message
                : "An unexpected error occurred.";

            logger.error("Unexpected application error: {}", message);

            setError(message);
        }
    }

    // Load tasks whenever the token changes
    useEffect(() => {
        // We use here an async operation `api.getTasks` so there can be a situation where:
        //     - Effect runs, reaches an asynchronous operation and waits for its completion
        //     - In the meantime, a dependency variable changes and the next run of the effect function starts (since the first run 
        //       still waits for an async operation to finish)
        //     - The second effect run finishes
        //     - The first effect run continues when its async operation has been finished

        // To prevent this, we use the `cancelled` variable:
        //     - When we wait for `api.getTasks` to finish, before the effect runs again, TypeScript runs the cleanup function which sets up 
        //       `cancelled = true`
        //     - The second run of the effect, runs the `setTasks(result)` function because this effect run created a new its own variable 
        //         `cancelled = false`, so the condition `if (!cancelled)` is satisfied.
        //     - the first effect run is resumed, starting from the next operation after `const result = await api.getTasks(token!);`
        //     - Since the cleanup function already ran, it set `cancelled = true` for the `cancelled` variable from the first run, 
        //         so now the condition `if (!cancelled)` is not satisfied in this run, so the code will not run and not override 
        //         effects of the first run.

        logger.trace("Entering useEffect(): load tasks");

        if (!token) {
            logger.debug("No authentication token. Clearing tasks and loading state.");
            setTasks([]);
            setLoading(false);
            return;
        }

        logger.debug("Authentication token changed. Loading tasks.");
        let cancelled = false;

        async function loadTasks() {
            logger.debug("Starting task loading");

            setLoading(true);
            setError("");

            try {
                const result = await api.getTasks(token!);

                logger.debug("Task loading request completed. Received {} tasks",
                    result?.length ?? 0);

                if (!cancelled) {
                    setTasks(result ?? []);

                    logger.info("Successfully loaded {} tasks",
                        result?.length ?? 0);
                } else {
                    logger.debug("Ignoring task loading result because effect was cancelled");
                }
            } catch (error) {
                if (!cancelled) {
                    logger.warn("Failed to load tasks");

                    handleApiError(error);
                } else {
                    logger.debug("Ignoring task loading error because effect was cancelled");
                }
            } finally {
                if (!cancelled) {
                    setLoading(false);

                    logger.debug("Task loading finished");
                }
            }
        }

        loadTasks();

        return () => {
            logger.debug("Cancelling loading tasks");

            cancelled = true;
        };
    }, [token]);

    // Login
    async function handleLogin(email: string, password: string) {
        // Errors from this function will be handled in the Login component

        logger.debug("Starting login process for email: {}", email);

        setError("");

        const response = await api.login(email, password);

        if (!response) {
            logger.warn("Login failed: no response received");

            throw new Error("Login failed: no response received");
        }

        localStorage.setItem("token", response.token);
        setToken(response.token);
        navigate("/home");

        logger.info("User successfully logged in. Navigating to /home.");
    }

    // Register
    async function handleRegister(email: string, password: string) {
        logger.debug("Starting registration process for email: {}", email);

        setError("");

        const response = await api.register(email, password);

        if (!response) {
            logger.warn("Registration failed: no response received");

            throw new Error("Registration failed: no response received");
        }

        localStorage.setItem("token", response.token);
        setToken(response.token);
        navigate("/home");

        logger.info("User successfully registered. Navigating to /home.");
    }

    // Logout
    function handleLogout() {
        logger.info("Logging out user");

        localStorage.removeItem("token");
        setToken(null);
        setTasks([]);
        setError("");
        navigate("/login");

        logger.debug("User logged out. Navigating to /login");
    }

    // Add task
    // async function addTask(title: string) {
    //     // This function displays tasks in order in which their creation were completed.
    //     // Here we add a fake delay when creating tasks - 5 sec when creating a task called "a",
    //     // and 1 sec when creating other tasks. 
    //     // So if we create at first task called "a" and then "b", we will see "b" first.
    //     logger.debug("Adding a task");

    //     if (!token) {
    //         logger.warn("Cannot create task: no authentication token");
    //         return;
    //     }

    //     setError("");

    //     try {
    //         const task = await api.createTask(title, token);

    //         if (!task) {
    //             logger.warn("Task creation returned no response");
    //             return;
    //         }

    //         // add a fake delay, different for creating different tasks, to test concurrency
    //         // when we create a task called `a`, we wait 5 sec, for other tasks we wait 1 sec
    //         await new Promise(resolve => setTimeout(
    //             resolve,
    //             title === "a" ? 5000 : 1000
    //         ));

    //         setTasks((previousTasks) => [...previousTasks, task]);

    //         logger.info("Successfully created task: {}", JSON.stringify(task, null, 2));
    //     } catch (error) {
    //         // Display an error in the App component. Additionally, throw an error because the Task
    //         // component that uses this function will additionally handle this error.
    //         logger.error("Failed to create task");

    //         handleApiError(error);
    //         throw error;
    //     }
    // }

    // Add a task
    const requestCounter = useRef(0);
    const completedTasks = useRef(new Map<number, Task>());
    const nextToDisplay = useRef(0);
    const pendingTitles = useRef(new Set<string>());

    async function addTask(title: string) {
        // Display tasks (add them to the `tasks` state). This function:
        //  - Displays tasks in the order in which they were requested.
        //  - prevents submitting multiple tasks with the same title before creation of this task is completed

        // ----------------------------------------------------------------------------------------------------------------
        // Fake delay when creating tasks
        // ----------------------------------------------------------------------------------------------------------------
        // Here we add a fake delay when creating tasks - 5 sec when creating a task called "a",
        // and 1 sec when creating other tasks. 
        // So if we create at first task called "a" and then "b", we will see "a" first even though task "b" will
        // be prepared first.

        // ---------------------------------------------------------------------------------------------------------------- 
        // Display tasks in the order in which they were requested 
        // ----------------------------------------------------------------------------------------------------------------
        // Tasks are displayed in the order in which they were requested to create, not in order in which their creation
        // was completed.
        // Here's how we display tasks in a correct order:
        //  - `requestId` - ID of a request / task. Indicates the order in which tasks were created - the first task has
        //      ID = 0, subsequent tasks have higher IDs
        //  - `completedTasks` - indicates which tasks are prepared, ready to display
        //  - `nextToDisplay` - indicates the ID of the task that we should display now

        // ---------------------------------------------------------------------------------------------------------------- 
        // prevent submitting multiple tasks with the same title before creation of this task is completed
        // ----------------------------------------------------------------------------------------------------------------
        // If a user tries to create a task with the same title more than once before creation of this task is completed, 
        // then this task will still be created only once (subsequent submissions will be ignored).
        // Once creation of the task is completed, a user can create another task with the same title.
        // We use for this the `pendingTitles` variable which holds titles of tasks for which we are waiting to be created.

        logger.debug("Adding a task");

        if (!token) {
            logger.warn("Cannot create task: no authentication token");
            return;
        }

        setError("");

        // Check if the user was already submitting a task with the same title
        if (pendingTitles.current.has(title)) {
            return;
        }

        // Add the title of the task that is currently being created to the list of tasks for which we are waiting
        // to be created
        pendingTitles.current.add(title);

        // Increase the `requestCounter.current` by 1 and return the old value of the `requestCounter.current`
        const requestId = requestCounter.current++;

        try {
            const task = await api.createTask(title, token);

            if (!task) {
                logger.warn("Task creation returned no response");
                return;
            }

            // add a fake delay, different for creating different tasks, to test concurrency
            // when we create a task called `a`, we wait 5 sec, for other tasks we wait 1 sec
            await new Promise(resolve => setTimeout(
                resolve,
                title === "a" ? 5000 : 1000
            ));

            completedTasks.current.set(requestId, task);

            // In this loop, we display tasks (add them to the `tasks` state) them in the order in which they 
            // were requested.
            while (completedTasks.current.has(nextToDisplay.current)) {
                const nextTask = completedTasks.current.get(nextToDisplay.current)!;

                setTasks(prev => [...prev, nextTask]);

                completedTasks.current.delete(nextToDisplay.current);
                nextToDisplay.current++;
            }
        } catch(error) {
            // Display an error in the App component. Additionally, throw an error because the Task
            // component that uses this function will additionally handle this error.
            logger.error("Failed to create task");

            handleApiError(error);
            throw error;
        } finally {
            pendingTitles.current.delete(title);
        }
    }

    // Remove task
    async function removeTask(id: number) {
        logger.debug("Starting deletion of task ID: {}", id);

        if (!token) {
            logger.warn("Cannot delete task ID {}: no authentication token", id);
            return;
        }

        setError("");

        try {
            await api.deleteTask(id, token);

            setTasks((previousTasks) =>
                previousTasks.filter((task) => task.id !== id)
            );

            logger.info("Successfully deleted task ID: {}", id);
        } catch (error) {
            // Display an error in the App component. Don't throw an error here because the TaskItem
            // component that uses this function doesn't handle errors.
            logger.error("Failed to delete task ID: {}", id);

            handleApiError(error);
        }
    }

    // Change task status
    async function changeTaskStatus(
        id: number,
        status: TaskStatus
    ) {
        logger.debug("Starting status update for task ID: {} to status: {}",
            id, status);

        if (!token) {
            logger.warn("Cannot update task ID {}: no authentication token", id);
            return;
        }

        setError("");

        try {
            const updatedTask = await api.updateTaskStatus(
                id,
                status,
                token
            );

            if (!updatedTask) {
                logger.warn("Task status update returned no response for task ID: {}", id);
                return;
            }

            setTasks((previousTasks) =>
                previousTasks.map((task) =>
                    task.id === id ? updatedTask : task
                )
            );

            logger.info("Successfully updated status of task ID: {} to {}",
                id, status);
        } catch (error) {
            // Display an error in the App component. Don't throw an error here because the TaskItem
            // component that uses this function doesn't handle errors.
            logger.error("Failed to update status of task ID: {}", id);

            handleApiError(error);
        }
    }

    return (
        <Routes>
            {/* Login */}
            <Route
                path="/login"
                element={
                    token
                        ? <Navigate to="/home" replace />
                        : <Login
                            onLogin={handleLogin}
                            onSwitchToRegister={() => navigate("/register")}
                        />
                }
            />

            {/* Register */}
            <Route
                path="/register"
                element={
                    token
                        ? <Navigate to="/home" replace />
                        : <Register
                            onRegister={handleRegister}
                            onSwitchToLogin={() => navigate("/login")}
                        />
                }
            />

            {/* Home */}
            <Route
                path="/home"
                element={
                    !token ? (
                        <Navigate to="/login" replace />
                    ) : (
                        <div className="app-container">
                            <header>
                                <h1>To-Do App</h1>

                                <button onClick={handleLogout}>
                                    Logout
                                </button>
                            </header>

                            {loading && <p>Loading tasks...</p>}

                            {error && <p className="error">{error}</p>}

                            {!loading && (
                                <TaskList
                                    tasks={tasks}
                                    onAdd={addTask}
                                    onRemove={removeTask}
                                    onStatusChange={changeTaskStatus}
                                />
                            )}
                        </div>
                    )
                }
            />

            {/* Redirect unknown URLs */}
            <Route
                path="*"
                element={
                    <Navigate
                        to={token ? "/home" : "/login"}
                        replace
                    />
                }
            />
        </Routes>
    );
}
```