# Authentication and Authorization

This document outlines the authentication and authorization processes implemented in the G1-T3 project, including how to send API requests with tokens and exclude specific endpoints from requiring authentication.

## Backend

```mermaid
graph TD
    A[User] -->|Sends login request| B[UsernamePasswordAuthenticationFilter]
    B -->|Calls| C[JwtAuthenticationFilter]
    C -->|Validates JWT| D[SecurityContext]
    D -->|Sets Authentication| E[SecurityContextHolder]
    E -->|Accesses secured endpoint| F[HttpSecurity]
    F -->|Checks roles and permissions| G{Authorization}
    G -->|Grants access| H[Secured Resource]
    G -->|Denies access| I[Access Denied]

    subgraph Configuration
        J[SecurityConfig]
        J --> B
        J --> C
        J --> D
        J --> E
        J --> F
    end
```

### Role-based Access Control for Endpoints
To restrict access to your API endpoints based on user roles using Spring Security's `@PreAuthorize` annotation

1. Controller Level Authorization

```java
@RestController
@RequestMapping("/api")
@PreAuthorize("hasRole('ADMIN')")
public class MyController {
    ...
}
```

2. Endpoint Level Authorization

```java
@PreAuthorize("hasRole('ADMIN')")
public String getUsernameInUpperCase() {
    return getUsername().toUpperCase();
}

@PreAuthorize("hasRole('ADMIN') or hasRole('PLAYER')")
public boolean isValidUsername3(String username) {
    //...
}
```

### Authorization and Excluding Endpoints

1. **SecurityConfig**

```java
@Configuration
@EnableWebSecurity
@Profile("!test")
public class SecurityConfig {

    @Autowired
    private JwtAuthenticationFilter jwtAuthenticationFilter;

    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http.csrf(csrf -> csrf.disable())
            .cors(cors -> cors.configurationSource(corsConfigurationSource()))
            .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth    // Here
                .requestMatchers("/authentication/**").permitAll()
                .requestMatchers("/leaderboard/**").permitAll()
                .requestMatchers("/profile/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .requestMatchers(HttpMethod.GET, "/matches/current/**").hasAnyRole("PLAYER", "USER", "ADMIN")    
                .anyRequest().authenticated())
                ... 
        return http.build();
    }
}
```

2. **JwtAuthenticationFilter**

Modify the `shouldNotFilter` method in [JwtAuthenticationFilter](https://github.com/G1-T3/g1-t3/tree/main/backend/src/main/java/com/project/G1_T3/authentication/filter/JwtAuthenticationFilter.java)

```java
@Override
protected boolean shouldNotFilter(@NonNull HttpServletRequest request) throws ServletException {
    String path = request.getRequestURI();
    return path.startsWith("/authentication/") 
        || path.startsWith("/ws/") 
        || path.startsWith("/profile/")
        || path.startsWith("/leaderboard/user/")
        || path.startsWith("/your/new/endpoint"); // Add your new endpoint here
}
```

## Frontend

### Sending API Requests with Token

1. **Axios Instance Configuration**: A configuration has been added to append the token when sending API requests [axios.ts](https://github.com/G1-T3/g1-t3/tree/main/frontend/lib/axios.ts)

```typescript
import axios from 'axios';
import Cookies from 'js-cookie';

const API_URL = process.env.NEXT_PUBLIC_API_URL;
const AUTH_TOKEN = 'authToken';

const axiosInstance = axios.create({
    baseURL: API_URL,
});

axiosInstance.interceptors.request.use(
    (config) => {
        const token = Cookies.get(AUTH_TOKEN);
        if (token && !config.url?.startsWith('/authentication/')) {
            config.headers.Authorization = `Bearer ${token}`;
        }
        return config;
    },
    (error: Error) => {
        return Promise.reject(error);
    }
);

export default axiosInstance;
```

### Example of API Request with Token

The `useCallback()` is not necessary in for all implementations.

```typescript
import axiosInstance from './axios';

// Example function to fetch user profile
  const fetchUsers = useCallback(() => {
    axiosInstance.get(
      new URL(
        `/admin/get-users?page=${currentPage}&size=${pageSize}&field=${sortingField}&order=${order}`,
        API_URL
      ).toString()
    ).then(response => {
      setUsers(response.data.content);
      setTotalPages(response.data.totalPages);
    }).catch(error => {
      showErrorToast("Internal Error", "Failed to retrieve users");
    }).finally(() => {
      setHasFetched(true);
      setLoading(false);
    })
  }, [currentPage, pageSize, sortingField, order, showErrorToast]);
```