# Client-Side Integration

This page explains how to embed the chatbot into your website.\
The integration is lightweight, secure, and only requires adding one code block to your HTML.

***

### 1. Overview

The chatbot interface is provided via the platform SDK, which you embed directly into your website's `<body>` tag.

The widget:

* Loads the chat interface
* Manages WebSocket connections
* Sends user messages securely
* Interacts with your backend token generation endpoint

Integration time: **2–3 minutes**

***

### 2. Installation Snippet

Place the following code **inside your `<body>` tag**, anywhere on your webpage.

Replace all `<PLACEHOLDERS>` with values from your onboarding email.

```html
<link rel="stylesheet" href="https://www.platform-widget-base.css">

<script src="https://www.virtual-agent-loader.js"></script>

<df-messenger
  location="<REGION_ID>"
  project-id="<PROJECT_ID>"
  agent-id="<AGENT_ID>"
  language-code="en"
  max-query-length="-1"
  allow-feedback="all">

  <df-messenger-chat-bubble
    chat-title="Call Companion">
  </df-messenger-chat-bubble>

</df-messenger>

<style>
  df-messenger {
    z-index: 999;
    position: fixed;
    bottom: 16px;
    right: 16px;

    /* Appearance */
    --df-messenger-font-color: #2B2B2B;
    --df-messenger-font-family: sans-serif;
    --df-messenger-chat-background: transparent;
    --df-messenger-message-user-background: #fce8e3;
    --df-messenger-message-bot-background: #f6f6f6;
  }
</style>
```

***

### 3. Widget Parameters (YAML)

This YAML snippet summarizes the required configuration values for clarity and reference.

```yaml
widget_parameters:
  location: "<REGION_ID>"        # Cloud region
  project-id: "<PROJECT_ID>"     # Project ID
  agent-id: "<AGENT_ID>"         # Platform Agent ID
  language-code: "en"            # Default language
  max-query-length: -1           # Unlimited input length
  allow-feedback: "all"          # User can rate the chatbot
```

***

### 4. Token Flow (how the frontend authenticates)

The widget **never uses service account keys**.

Instead, the browser calls your backend:

```yaml
authentication_flow:
  steps:
    - browser_calls_backend: "/generate_token"
    - backend_validates_origin: true
    - backend_returns:
        - access_token
        - origin
        - iss
    - browser_initializes_chat_session_with_token: true
```

This protects your platform and prevents credential leaks.

***

### 5. Styling and Customization

You can modify the chat bubble, floating location, color palette, and fonts using CSS variables.

Common examples:

```css
df-messenger {
  --df-messenger-message-bot-background: #f1f1f1;
  --df-messenger-message-user-background: #ffe8d6;
  --df-messenger-font-family: 'Inter', sans-serif;
}
```

#### Popular customization options

```yaml
custom_options:
  position:
    bottom: "16px"
    right: "16px"

  colors:
    user_message: "#ffe8d6"
    bot_message: "#f1f1f1"
    font_color: "#333333"

  fonts:
    primary: "Inter, sans-serif"
```

***

***

### 6. Troubleshooting

#### Problem: Chat widget does not load

If the conversational widget fails to appear or initialize correctly on your website, one of the most common causes is a violation of the site's content security policy (CSP).

#### Problem: “Unauthorized Origin”

Ensure your domain is in the backend `ALLOWED_ORIGINS` list.

#### Problem: Widget loads but cannot connect

Backend `/validate_token` may be rejecting the token.
