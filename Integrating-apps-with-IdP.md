# Client (RdP)
>
1. You'll need a file `oidcconfig.ts` with the following objects:
`export const OIDC_CLIENT_PARAMS = {`
  `scope: 'openid offline_access basic_profile email role',`
  `state: 'texas',`
  `prompt: 'consent'`
`};`
>
`export const OIDC_IDP_ISSUER_URL = 'http://localhost:4001/oidc';`
>
`export const OIDC_CLIENT_METADATA_BASIC: ClientMetadata = {
  client_id: 'oidc-client-test',
  client_secret: 'pppssssssttttheykidwantsomekandy',
  redirect_uris: ['http://localhost:3001/oidc/auth/callback'],
  response_types: ['code'],
  token_endpoint_auth_method: 'client_secret_basic'
};`