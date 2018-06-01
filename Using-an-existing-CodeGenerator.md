You can get a code generator for a specific language by using `CodeGeneratorFactory`'s _GetCodeGenerator_ method, specifying the target language the generator will output. You will then be able to generate code from a compile unit by calling the _Generate_ method on the code generator and passing a CodeCompileUnit and a StreamWriter.  
If you want to handle the generator output in a different you can pass an object implementing the ICodeWriter interface instead of a StreamWriter.
The following example demonstrate how to generate VB.net code from a compile unit and output it to a file called test.vb
```C#
var codeGenerator = CodeGeneratorFactory.GetCodeGenerator(Language.VisualBasic);
using (StreamWriter sw = new StreamWriter("test.vb"))
{
    codeGenerator.Generate(compileUnit, sw);
}
```
Currently the only generators provided by CodeDomExt are for c# and vb.net 
# Options
It is possible to specify different options for the code generator by passing to the _GetCodeGenerator_ method an instance of GeneratorOptions. The options that can be set are:
* **IndentString**: the string to be used for indentation, by default it is set to 4 spaces.
* **AlwaysUseFullyQualifiedName**: if true the generator will always output the fully qualified name for types.
* **DoConsistencyChecks**: (only partially implemented) if true, during code generation, an exception will be thrown when encountering ambiguities (e.g. a private interface member).
* **UseBlockWhenSingleStatement**: (not yet implemented, always considered true by default implementations) if true the code generator will always output blocks (e.g. {} in c#) when outputting statements for ifs, iteration and similar, even when there is a single statement.
* **DoNamingConventionChecks**: (not yet implemented, always considered false by default implementations) if true the generator will warn the user when an identifier does not respect the language naming conventions.