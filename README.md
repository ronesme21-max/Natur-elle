# Natur-elle

## Comptes utilisateurs

Les comptes sont gérés par Supabase Auth et les profils sont enregistrés dans PostgreSQL.

1. Créez un projet Supabase, puis exécutez `supabase/schema.sql` dans l’éditeur SQL du projet.
2. Dans `index.html`, remplacez `SUPABASE_URL` par l’URL du projet et `SUPABASE_ANON_KEY` par sa clé publique (anon/publishable). N’utilisez jamais la clé `service_role` dans le navigateur.
3. Configurez les URL de redirection et la confirmation des e-mails dans les paramètres d’authentification Supabase.
4. Servez le site via HTTPS ou un serveur local plutôt que d’ouvrir directement le fichier HTML.

La table `profiles` applique la sécurité au niveau des lignes : chaque utilisateur authentifié ne peut lire et modifier que son propre profil. Les mots de passe sont gérés par Supabase Auth et ne sont pas stockés dans cette table.