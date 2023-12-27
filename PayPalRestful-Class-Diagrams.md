See https://github.com/mermaidjs/mermaidjs.github.io/blob/master/classDiagram.md?plain=1 for examples

```mermaid
 classDiagram
      Animal <|-- Duck
      Animal <|-- Fish
      Animal <|-- Zebra
      Animal : +int age
      Animal : +String gender
      Animal: +isMammal()
      Animal: +mate()
      class Duck {
          +String beakColor
          +swim()
          +quack()
       }
      class Fish {
          -int sizeInFeet
          -canEat()
      }
      class Zebra{
          +bool is_wild
          +run()
      }    
```

```mermaid
 classDiagram
      class ErrorInfo {
          #array errorInfo
          +getErrorInfo(): array
          +copyErrorInfo(): void
          #setErrorInfo(): void
          #resetErrorInfo(): void
       }
      class Helpers {
          +arrayDiffRecursive(): array$
          +convertPayPalDate2Db(): string$
          +getDaysTo(): string$
          +getDaysFrom(): string$
      }
      class Logger {
          #bool debug$
          #string debugLogFile$
          +enableDebug(): void
          +disableDebug(): void
          +logJSON(): string$
          +write(): void
      }
```