<p align="center">
  <a href="https://www.winnovative-software.com"><img src="https://raw.githubusercontent.com/winnovative/winnovative-files/main/next/winnovative-software-logo.png" alt="Winnovative Software" height="64"></a>
</p>

# Winnovative Software

We build PDF libraries for .NET. This account holds the public code of **Winnovative PDF Next**: samples you can run, instructions for AI coding assistants and the client libraries of other languages.

## Winnovative PDF Next

One library, in the `Winnovative.Pdf.Next` namespace, that turns HTML, Word, Excel, RTF and Markdown into PDF and creates, edits, merges, splits and secures PDF documents. It runs on Windows, Linux and macOS, on x64 and ARM64.

```csharp
using Winnovative.Pdf.Next;

HtmlToPdfConverter converter = new HtmlToPdfConverter();
byte[] pdf = converter.ConvertUrl("https://www.winnovative-software.com");
File.WriteAllBytes("page.pdf", pdf);
```

- [Product page](https://www.winnovative-software.com/winnovative-pdf-next-dotnet), [documentation](https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/) and [online demo](https://www.winnovative-software.com/winnovative-pdf-next-aspnet-demo/)
- NuGet: [`Winnovative.Pdf.Next`](https://www.nuget.org/packages/Winnovative.Pdf.Next); the packages of each platform are in the [Winnovative profile](https://www.nuget.org/profiles/Winnovative)

## Repositories

| Repository | What it is for |
|---|---|
| [winnovative-next-samples](https://github.com/winnovative/winnovative-next-samples) | C# quickstarts, the samples of the documentation as files, the demo applications and a program for each of Java, Python, Node.js, PHP and Go |
| [winnovative-agent-skills](https://github.com/winnovative/winnovative-agent-skills) | Skills and rule files that teach an AI coding assistant the API of the library |
| [winnovative-next-client-go](https://github.com/winnovative/winnovative-next-client-go) | The Go module of the Self-hosted Service |
| [winnovative-next-client-php](https://github.com/winnovative/winnovative-next-client-php) | The source of the Composer package of the Self-hosted Service |

## Java, Python, Node.js, PHP and Go

An application written in one of these languages calls the [Winnovative PDF Next Self-hosted Service](https://www.winnovative-software.com/winnovative-pdf-next-service), which you start on your own machines as a Docker container or as an installed program. Each language has its package: [Maven Central](https://central.sonatype.com/artifact/com.winnovative-software/winnovative-next-client), [PyPI](https://pypi.org/project/winnovative-next-client/), [npm](https://www.npmjs.com/package/@winnovative/next-client), [Packagist](https://packagist.org/packages/winnovative/next-client) and the [Go module](https://github.com/winnovative/winnovative-next-client-go). A .NET application can call the service too, with [`Winnovative.Pdf.Next.Client`](https://www.nuget.org/packages/Winnovative.Pdf.Next.Client).

## Moving from Winnovative Classic

The [migration guide](https://www.winnovative-software.com/winnovative-classic-to-next-migration) shows two ways: keep the Classic code and replace only the package, or rewrite for the Next API.

## Download, licenses, answers

[Download](https://www.winnovative-software.com/download) the evaluation package, see the [licenses](https://www.winnovative-software.com/buy) or read the [FAQ](https://www.winnovative-software.com/faq).
