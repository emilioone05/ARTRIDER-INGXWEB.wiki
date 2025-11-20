## Pages  
En resumen, pages estaria destinado a los html y componentes que se van a mostrat y que el usuario va a ver  
<img width="333" height="158" alt="image" src="https://github.com/user-attachments/assets/ba80f84e-6b2b-440d-a116-f7ed8318d041" />  
Esta carpeta esta estructurizada por el login el register y el home, los cuales cada una de esas carpetas contienen un html,un css y un documento de typescript que es donde se maneja toda la logica de cada uno de los componentes  

<img width="293" height="396" alt="image" src="https://github.com/user-attachments/assets/e5e11eb8-c306-48b7-8754-27133c5c6aec" />  
  
## Login.ts
```java
import { Component, ChangeDetectionStrategy } from '@angular/core';
import { FormBuilder, FormGroup, Validators, ReactiveFormsModule } from '@angular/forms';

import { AuthService } from '../../services/auth';
import { Router, RouterLink } from '@angular/router'; // router
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-login',
  standalone: true,
  imports: [
    CommonModule,
    ReactiveFormsModule,
    RouterLink
  ],
  templateUrl: './login.html',
  styleUrls: ['./login.css'],
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class LoginComponent {
  loginForm: FormGroup;
  errorMessage: string | null = null;

  constructor(
    private fb: FormBuilder,
    private authService: AuthService,
    private router: Router // Inyectamos el Router
  ) {
    this.loginForm = this.fb.group({
      email: ['', [Validators.required, Validators.email]],
      password: ['', [Validators.required]]
    });
  }

  async onSubmit(): Promise<void> {
    if (this.loginForm.invalid) { return; }
    this.errorMessage = null;

    // Separamos email y password para pasarlos al servicio
    const { email, password } = this.loginForm.value;

    try {
      // Llamamos al servicio
      await this.authService.login(email, password);

      // Si todo sale bien, redirigimos al usuario
      this.router.navigate(['/home']); // <-- Puedes cambiar '/' por '/dashboard' o '/home'

    } catch (error: any) {
      // Si Firebase da un error, lo mostramos
      this.errorMessage = 'Email o contraseña incorrectos.';
    }
  }
}

```
