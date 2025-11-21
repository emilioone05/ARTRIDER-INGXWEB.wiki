## Pages  
En resumen, pages estaria destinado a los html y componentes que se van a mostrat y que el usuario va a ver  
<img width="333" height="158" alt="image" src="https://github.com/user-attachments/assets/ba80f84e-6b2b-440d-a116-f7ed8318d041" />  
Esta carpeta esta estructurizada por el login el register y el home, los cuales cada una de esas carpetas contienen un html,un css y un documento de typescript que es donde se maneja toda la logica de cada uno de los componentes  

<img width="293" height="396" alt="image" src="https://github.com/user-attachments/assets/e5e11eb8-c306-48b7-8754-27133c5c6aec" />  
<br>  

## Register.ts  

<br>

```java
import { Component, ChangeDetectionStrategy } from '@angular/core';
import {
  FormBuilder,
  FormGroup,
  Validators,
  ReactiveFormsModule,
  AbstractControl,
  ValidationErrors,
  ValidatorFn
} from '@angular/forms';
import { Router, RouterLink } from '@angular/router';
import { CommonModule } from '@angular/common';
import { AuthService } from '../../services/auth';

// ======================================
// == VALIDACIÓN DE CONTRASEÑAS IGUALES ==
// ======================================
export const passwordMatchValidator: ValidatorFn = (
  control: AbstractControl
): ValidationErrors | null => {
  const password = control.get('password');
  const confirmPassword = control.get('confirmPassword');

  // Si los campos no coinciden, devuelve un error
  if (password && confirmPassword && password.value !== confirmPassword.value) {
    return { passwordMismatch: true };
  }

  // Si coinciden, devuelve null (sin error)
  return null;
};


@Component({
  selector: 'app-register',
  standalone: true,
  imports: [
    CommonModule,
    ReactiveFormsModule,
    RouterLink
  ],
  templateUrl: './register.html',
  styleUrls: ['./register.css'],
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class RegisterComponent {
  registerForm: FormGroup;
  errorMessage: string | null = null;

  constructor(
    private fb: FormBuilder,
    private authService: AuthService,
    private router: Router
  ) {
    this.registerForm = this.fb.group({
      // ======================================
      // == CAMPOS DEL FORMULARIO COMPLETOS ==
      // ======================================
      email: ['', [Validators.required, Validators.email]],
      password: ['', [Validators.required, Validators.minLength(6)]],
      confirmPassword: ['', [Validators.required]], 

      // Campos extra del formulario
      name: ['', [Validators.required]],
      phone: ['', [Validators.required]],
      dob: ['', [Validators.required]],
      role: ['cliente', [Validators.required]] 
    }, {
      // ======================================
      // == APLICAR EL VALIDADOR AL GRUPO ==
      // ======================================
      validators: passwordMatchValidator
    });
  }

  async onSubmit(): Promise<void> {
    this.errorMessage = null;

    // ======================================
    // == VALIDACIÓN ANTES DE ENVIAR ==
    // ======================================
    if (this.registerForm.invalid) {

      // Chequeo específico para el error de contraseñas
      if (this.registerForm.errors?.['passwordMismatch']) {
        this.errorMessage = 'Las contraseñas no coinciden.';
      } else {
        // Mensaje genérico si falta otro campo
        this.errorMessage = 'Por favor, completa todos los campos requeridos.';
      }
      return; // Detiene la ejecución
    }

    // Obtenemos todos los valores del formulario
    const { email, password, name, phone, dob, role } = this.registerForm.value;

    try {
      // ======================================
      // == PASO 1: Crear usuario en Auth ==
      // ======================================
      const userCredential = await this.authService.register(email, password);

      const uid = userCredential.user.uid;

      // ======================================
      // == PASO 2: Preparar datos extra ==
      // ======================================
      const userData = {
        email,
        name,
        phone,
        dob,
        role,
        createdAt: new Date() 
      };

      // ======================================
      // == PASO 3: Guardar datos en Firestore ==
      // ======================================
      // (Debes crear esta función 'saveUserData' en tu AuthService)
      await this.authService.saveUserData(uid, userData);

      // Si todo sale bien, lo mandamos al login
      this.router.navigate(['/login']);

    } catch (error: any) {
      // ======================================
      // == MANEJO DE ERRORES DE FIREBASE ==
      // ======================================
      if (error.code === 'auth/email-already-in-use') {
        this.errorMessage = 'Este email ya está en uso.';
      } else {
        console.error(error); // Muestra el error real en la consola
        this.errorMessage = 'Ocurrió un error inesperado al registrarse.';
      }
    }
  }
}
```   

El register se va a encargar de recibir ls formularios el cual el usuario va a llenar, despues los valida si son correctos(manejo de errores, si un correo ya esta en uso) y manda al Auth para crear la credenciales en donde se va a enviar el correo y la contraseña, ademas de asignarle su Id, despues los almacena en firestore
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
      this.router.navigate(['/home']); // <-- A DONDE SE VA A REDIRIGIR SI ES EXITOSO

    } catch (error: any) {
      // Si Firebase da un error, lo mostramos
      this.errorMessage = 'Email o contraseña incorrectos.';
    }
  }
}

```  
El login se va a encargar de validar y gestionar tanto el correo como la contraseña mediante el AuthService hacia firebase donde si es exitoso lo va redirigir hacia el HOME  
## Home.ts
<br>  
  
```java
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';
import { Router } from '@angular/router';
import { AuthService } from '../../services/auth';

@Component({
  selector: 'app-home',
  standalone: true,
  imports: [CommonModule],
  templateUrl: './home.html',
  styleUrls: ['./home.css']
})
export class HomeComponent {

  constructor(
    private authService: AuthService,
    private router: Router
  ) {}

  async logout(): Promise<void> {
    try {
      await this.authService.logout();
    } finally {
      // aunque falle, redirigimos al login
      this.router.navigate(['/login']);
    }
  }

}
```