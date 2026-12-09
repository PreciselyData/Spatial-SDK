# LDAP Integration

Keycloak can delegate user authentication to any LDAP or Active Directory (AD) server through its **User Federation** feature. Once an LDAP server is configured, Keycloak treats it as an extension of its local user database.

When a user is not found in the local database, Keycloak searches the configured LDAP server. If the user is found, Keycloak imports the user account into the local database (the username and email address must both be unique). User credentials are not imported; authentication continues to be delegated to the LDAP server.

If multiple LDAP servers are configured, the authentication order can be managed in the **Manage Priority** tab.

## Configure LDAP Federation

1. Log in to the Keycloak Admin Console.
2. Switch to the **Spatial** realm.
3. Select **User Federation** and click **LDAP** from the **Add Provider** menu.
4. Enter a value for **UI Display Name**, for example:

   ```text
   ldap
   ```

5. Select the appropriate **Vendor**, for example:

   ```text
   Other
   ```

6. Enter the LDAP server URL, for example:

   ```text
   ldap://my-ldap-server:389
   ```

7. Click **Test Connection**.
8. Enter the service account distinguished name (DN) in **Bind DN**, for example:

   ```text
   cn=Manager,dc=maxcrc,dc=com
   ```

9. Enter the service account password in **Bind Credentials**.
10. Click **Test Authentication**.
11. Set **Edit Mode** to:

    ```text
    READ_ONLY
    ```

12. Enter the user search base in **Users DN**, for example:

    ```text
    ou=People,dc=maxcrc,dc=com
    ```

13. Specify the LDAP username attribute in **Username LDAP Attribute**, for example:

    ```text
    uid
    ```

14. Ensure **Import Users** is enabled.
15. Configure any additional options as required.
16. Click **Save** to create the LDAP federation provider.

## Verify User Import

Authenticate using an LDAP user account and request an access token.

If a valid token is returned, the LDAP user has been successfully imported into Keycloak and linked to the LDAP federation provider.

1. Open the user details page in Keycloak.
2. Verify that the **Federation Link** field references the LDAP provider.

## Role Management

After a user has been imported, the Spatial SDK can manage user roles and ACL assignments through Keycloak.

> **Best Practice**
>
> Remove any ACL assignments associated with a user before deleting the user account from Keycloak.

---

# Identity Provider (IdP) Integration

If your organization already has an OpenID Connect (OIDC) Identity Provider (IdP), Keycloak can delegate authentication to that provider instead of using the local Keycloak user database.

When a user authenticates successfully through the external IdP for the first time, Keycloak imports the user account and creates a federation link. User credentials are not imported. After the account has been imported, the Spatial SDK can manage the user's roles and ACL assignments.

> **Prerequisite**
>
> Ensure that an OIDC client application has been created and configured in your IdP before starting the integration.

## Configure an OIDC Identity Provider

1. Log in to the Keycloak Admin Console.
2. Switch to the **Spatial** realm.
3. Select **Identity Providers** and click **OpenID Connect v1.0** from the **Add Provider** menu.
4. Enter an **Alias**, for example:

   ```text
   oidc
   ```

5. Enter the OIDC discovery endpoint in **Discovery Endpoint**, for example:

   ```text
   https://your-idp-issuer-url/.well-known/openid-configuration
   ```

6. Click **Show Metadata** to verify that the OIDC endpoints can be discovered successfully.
7. Enter the **Client ID**.
8. Enter the **Client Secret**.
9. Enable **Store Tokens**.
10. Enable **Store Token in Session**.
11. Click **Save** to create the identity provider.

Keycloak does not authenticate users against an external IdP directly. Instead, it redirects users to the configured IdP, where authentication takes place.

---

# Keycloak Versions Earlier Than 26.0

Configure your IdP as the default identity provider so that all users, except `admin`, are redirected to it for authentication.

## Configure the Default Identity Provider

1. In the **Spatial** realm, select **Authentication**.
2. Open the **Browser** flow.
3. Select **Identity Provider Redirector**.
4. Open **Settings**.
5. Set **Default Identity Provider** to your IdP.

## Disable First Login Profile Verification

By default, Keycloak prompts users to review their profile information during their first login.

To disable this behavior:

1. Navigate to **Authentication** → **Flows**.
2. Open **First Broker Login**.
3. Select **Review Profile**.
4. Set **Update Profile on First Login** to **Off**.

The default setting is **Missing**.

---

# Keycloak 26.0 and Later

Starting with Keycloak 26.0, organizations can map email domains to specific identity providers and automatically redirect users to the correct IdP.

Users must sign in with their email address during the first login.

## Configure Domain-Based Authentication

1. Enable the **Organizations** feature in **Realm Settings**.
2. Select **Organizations** and click **Create Organization**.
3. Enter an organization name and save it.
4. Select **Domains** and click **Add Domain**.
5. Enter the email domain. For example, for `user@test.com`, enter:

   ```text
   test.com
   ```

6. Select the IdP responsible for authenticating users from that domain.
7. Enable **Auto Redirect** and save the configuration.

## User Login Flow

When a user signs in with an email address for the first time:

1. Keycloak determines the email domain.
2. The user is automatically redirected to the mapped IdP.
3. Authentication is performed by the external IdP.
4. Upon successful authentication, the user account is imported into Keycloak and linked to the identity provider.

After the first successful login, users can login using either their username or email address.

> **Note**
>
> The `admin` account is always authenticated against the local Keycloak user database and is never redirected to an external identity provider.