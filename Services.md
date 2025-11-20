En esta carpeta simplemente es donde se van a almacenar los diferentes servicios de angular
como los de firebase 
```java
import { Injectable, inject } from '@angular/core';
import {
  Auth,
  createUserWithEmailAndPassword,
  signInWithEmailAndPassword,
  signOut,
  authState
} from '@angular/fire/auth';
import {
  Firestore,
  doc,
  setDoc
} from '@angular/fire/firestore';

@Injectable({
  providedIn: 'root'
})
export class AuthService {

  private auth: Auth = inject(Auth);
  private firestore: Firestore = inject(Firestore);

  readonly authState = authState(this.auth);

  constructor() { }
  register(email: string, password: string) {

    return createUserWithEmailAndPassword(this.auth, email, password);
  }
  login(email: string, password: string) {
    return signInWithEmailAndPassword(this.auth, email, password);
  }
  logout() {
    return signOut(this.auth);
  }
  saveUserData(uid: string, data: any) {
    const userDocRef = doc(this.firestore, `users/${uid}`);

    return setDoc(userDocRef, data);
  }
}

```  
Aqui es donde hago los debidos imports del autheticacion(firebase) y el injectable una clase de angular 