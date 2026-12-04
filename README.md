# Matériel UHA

Application responsive de suivi du matériel de l’Université Haute-Alsace. Elle contient cinq vues de gestion, une démo locale avec données d’exemple, et un client Supabase optionnel.

## Démarrer

```bash
npm install
npm run dev
```

Sans variables Supabase, l’application fonctionne en mode démo et conserve les modifications dans le stockage local du navigateur. Le sélecteur de rôle en haut à droite permet d’essayer les vues étudiant, professeur et administrateur.

## Supabase

1. Créez un projet Supabase et exécutez [`supabase/schema.sql`](supabase/schema.sql) dans l’éditeur SQL.
2. Créez un bucket Storage nommé `item-photos` (ou utilisez le bloc Storage du schéma).
3. Dans **Authentication → Sign-in method**, activez l’authentification anonyme pour permettre les actions invitées au niveau 0. Dans **Authentication → Providers → Email**, désactivez **Confirm email** pour que les nouveaux comptes puissent se connecter sans validation par e-mail.
4. Créez le premier compte depuis l’application, puis attribuez-lui le rôle administrateur dans l’éditeur SQL :

```sql
update public.profiles
set role = 'admin', verified = true, protected_admin = true
where email = 'admin@exemple.fr';
```

5. Copiez `.env.example` vers `.env.local` et renseignez l’URL du projet et sa clé publique `anon`/publishable. Ne mettez jamais la clé `service_role` dans l’application web.

Les rôles, les niveaux d’accès et les mutations sont contrôlés par les politiques RLS du schéma. La suppression d’un compte Auth depuis l’application passe par une Edge Function qui vérifie le rôle admin. La clé `service_role` reste côté serveur; ne l’ajoutez jamais au frontend.

Pour activer la suppression des comptes depuis l’onglet **Comptes**, déployez la fonction sécurisée après avoir lié le projet :

```bash
supabase login
supabase link --project-ref VOTRE_PROJECT_REF
supabase functions deploy delete-user
```

La fonction utilise les secrets fournis côté serveur par Supabase et vérifie que l’appelant est administrateur. Ne copiez jamais la clé `service_role` dans `.env.local`, dans les secrets GitHub consommés par le build frontend ou dans le code du site.

Le bouton **Signaler un bug** enregistre les messages dans `public.bug_reports`. Les utilisateurs peuvent envoyer un signalement, mais les politiques RLS réservent sa lecture et son traitement aux administrateurs. Exécutez à nouveau le schéma SQL mis à jour pour créer cette table et ses policies.

## GitHub Pages

1. Poussez ce projet dans un dépôt GitHub.
2. Dans **Settings → Pages**, choisissez **GitHub Actions** comme source.
3. Pour utiliser le backend réel, ajoutez `VITE_SUPABASE_URL` et `VITE_SUPABASE_ANON_KEY` dans **Settings → Secrets and variables → Actions**. Sans elles, Pages publie la démo locale.
4. Poussez sur la branche `main`. Le workflow `.github/workflows/deploy.yml` construit puis publie `dist/`.
5. Dans Supabase **Authentication → URL Configuration**, ajoutez l’URL GitHub Pages aux URL autorisées et configurez le Site URL.

Le préfixe de chemin est déduit du nom du dépôt pendant le workflow Pages. Pour un domaine personnalisé, ajoutez-le dans les paramètres Pages et ajustez `vite.config.ts` si le projet est servi à la racine.

## Vérification

```bash
npm run build
npm run lint
```
