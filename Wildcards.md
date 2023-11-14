# Wildcards

## Function Structure

Wildcard String: `"fn[fName]([args])*{-[code]-}"`

<pre>
fn <kbd>main<kbd>fName</kbd></kbd>(<kbd>command<kbd>args</kbd></kbd>) 
{-
    <kbd>echo hi<kbd>code</kbd></kbd>
-}
</pre>

## Initializer

Wildcard String: `"@init"`

`Start position have to be 0.`

<pre>
<kbd><kbd>@init</kbd><kbd>[Line 0, Position 0]</kbd></kbd>
// \-> <kbd>@echo off & setlocal enabledelayedexpansion</kbd>

fn main() 
{-
    echo hi
-}
</pre>

## Debugger

Wildcard String: `";debugger"`

<pre>
@init

fn main() 
{-
    echo hi
    <kbd>;debugger</kbd>
-}
</pre>

## Return

Wildcard String: `"./return([args])"`

<pre>
@init

fn main() 
{-
    ; var = ./get()
    <kbd>echo %var%
 <kbd>\-> hello</kbd></kbd>
-}

fn get()
{-
    <kbd>./return(hello)</kbd>
-}
</pre>

## Comments

Wildcard String: `"/\*\*[comment]\*\*/"`
                 `"//[comment]\r\n"`

<pre>
@init

<kbd>
<kbd>/**</kbd>*******************************************************************

**      Aesthetic Multi Line Example

*******************************************************************<kbd>**/</kbd>
</kbd>
fn main() 
{-
    echo hi
    <kbd><kbd>//</kbd> some oneline comment</kbd>
-}
</pre>

## Define [Pure]

Wildcard String: `"define[name]=[value]\r\n"`
                 `";[name]=[value]\r\n"`

<pre>
@init

fn main() 
{-
    ; var = "Hello World!"
    define var = "WHOAA"
-}
</pre>

## Define [With Function]

Wildcard String: `"define[name]=*./[functionName]([args])"`
                 `";[name]=*./[functionName]([args])"`

<pre>
@init

fn main() 
{-
    <kbd>define <kbd><kbd>var</kbd>name</kbd> = ./<kbd><kbd>get</kbd>functionName</kbd>()</kbd>
    // OR
    <kbd>;<kbd><kbd>var</kbd>name</kbd> = ./<kbd><kbd>get</kbd>functionName</kbd>()</kbd>

    echo %var%
-}

fn get()
{-
    <kbd>./return(hello)</kbd>
-}
</pre>

## Import [LOCAL]

Wildcard String: `"./import([args])"`

<pre>
<kbd>filepath: fmt/system.clee</kbd>
#Clee:Library
fn substring(src, index, length)
{-
    ./return(!src:~%index%,%length%!)
-}
</pre>

<pre>
@init
./import(<kbd>imported functions</kbd>, <kbd>filePath</kbd>)
./import(<kbd>filePath</kbd>) // imports all of functions in file

./import(<kbd>substring</kbd>, <kbd>fmt/system</kbd>)

fn main() 
{-
    ; var=./substring("hello", 2, 2)
-}
</pre>

## Invoking

Wildcard String: `"./[functionName]([args])"`

<pre>
@init

fn main() 
{-
    <kbd>./print("hello world!")</kbd>
-}

<kbd>fn <kbd>print</kbd>(var)</kbd>
{-
    echo %var%
-}
</pre>

