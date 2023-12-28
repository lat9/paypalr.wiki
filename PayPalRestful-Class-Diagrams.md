See https://github.com/mermaidjs/mermaidjs.github.io/blob/master/classDiagram.md?plain=1 for examples

```mermaid
 classDiagram
      `Common\ErrorInfo` <|-- `Api\PayPalRestfulApi`
      `Common\Helpers` o-- `Api\PayPalRestfulApi`
      `Common\Logger` o-- `Api\PayPalRestfulApi`
      `Token\TokenCache` o-- `Api\PayPalRestfulApi`
      `Common\Logger` o-- `Token\TokenCache`
      class `Api\PayPalRestfulApi` {
          #`Common\Logger` log
          #TokenCache tokenCache
          #string endpoint
          -string clientId
          -string clientSecret
          #ch
          #array curlOptions
          #string paypalRequestId
          #string paypalMockResponse
          #bool keepTxnLinks
          +close(): void
          +setMockResponse(): void
          +setKeepTxnLinks(): void
          +createOrder(): bool|array
          +getOrderStatus(): bool|array
          +confirmPaymentSource(): bool|array
          +captureOrder(): bool|array
          +authorizeOrder(): bool|array
          +capturePayment(): bool|array
          +reauthorizePayment(): bool|array
          +voidPayment(): bool|array
          +refundCaptureFull(): bool|array
          +refundCapturePartial(): bool|array
          #refundCapture(): bool|array
          +validatePayPalCredentials(): bool
          #getOAuth2Token(): string
          #setAuthorizationHeader(): string
          #curlPost(): bool|array
          #curlGet(): bool|array
          #curlPatch(): bool|array
          #issueRequest(): bool|array
          #handleCurlError(): void
          #handleResponse(): bool|array
      }
      class `Common\ErrorInfo` {
          #array errorInfo
          +getErrorInfo(): array
          +copyErrorInfo(): void
          #setErrorInfo(): void
          #resetErrorInfo(): void
       }
      class `Common\Helpers` {
          +arrayDiffRecursive(): array$
          +convertPayPalDate2Db(): string$
          +getDaysTo(): string$
          +getDaysFrom(): string$
      }
      class `Common\Logger` {
          #bool debug$
          #string debugLogFile$
          +enableDebug(): void
          +disableDebug(): void
          +logJSON(): string$
          +write(): void
      }
      class `Token\TokenCache` {
          -string encryptionAlgorithm
          -int encryptionAlgoIvLen
          -string clientSecret
          #setEncryptionAlgorithm(): string
          +get(): string
          +save(): void
          +clear(): void
      }
```