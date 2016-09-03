<p>I wanted to give a little demo of a function constructed using the <a href="https://github.com/Tiberriver256/PoshAltiris" rel="nofollow">PowerShell PoshAltiris module</a> to show how you might use it to programmatically execute tasks / jobs by name on the Altiris server usinng PowerShell</p>

<p>The cmdlet that we want to use is called&nbsp;<strong>Invoke-Task</strong>&nbsp;there is no existing help for this because Symantec has not provided any documentation on the webservice in their ASDK. I do know from running&nbsp;<strong>Help Invoke-Task</strong>&nbsp;though that it is going to require three parameters to run successfully (taskGuid, executionName and inputParameters)&nbsp;</p>

<pre><code>PS C:\&gt; help invoke-task

NAME
    Invoke-Task

SYNOPSIS


SYNTAX
    Invoke-Task [-taskGuid] &lt;Guid&gt; [-executionName] &lt;String&gt; [-inputParameters] &lt;String&gt; [-Server] &lt;String&gt;
    [[-Credential] &lt;PSCredential&gt;] [&lt;CommonParameters&gt;]</code></pre>

<p>I did a quick Google and found <a href="https://www.symantec.com/connect/downloads/asdk-75-executing-task-using-powershell">some sample code for this webservice from Lcode</a> (Also using PowerShell, but I think you will like using the module much better).</p>

<p>It looks from his code to be something similar to the following for a description of the required parameters:</p>

<p><b>taskGuid</b>&nbsp;- The Guid of the task you would like to execute</p>

<p><strong>executionName</strong>&nbsp;- The name of the instance of the task you would like to show in the NS console</p>

<p><strong>inputParameters</strong>&nbsp;- An xml file that houses required parameters (@AssignedResources and @CompRequirements) which I can describe a bit further here:</p>

<ul>
	<li>@AssignedResources - A comma delimited string containing Guids for resources you would like to target with the task (We know from how the console works this could either be the Guid of a collection / filter or a computer)</li>
	<li>@CompRequirements - Short for completion requirements. Three settings are available here MinWaitTime, MaxWaitTime and MinCompletion (I can't find any more documentation on these and their possible formats)</li>
	<li>Additional input parameters that are created on a job are created using &lt;paramater&gt;&lt;name&gt;NameHere&lt;/name&gt;&lt;value&gt;ValueHere&lt;/value&gt;&lt;/parameter&gt;</li>
</ul>

<p>Cool! But looks kind of complicated to gather all of that information. So lets break down exactly what we would need to do to make this as simple as giving a function an array of computernames and a taskname and watching the magic happen.</p>

<p>&nbsp;</p>

<p><b>Step 1&nbsp;- Get the taskGuid from the task name</b></p>

<p>This is pretty straightforward</p>

<pre><code>Get-ItemsByName -itemName $TaskName -Server $Server</code></pre>

<p>&nbsp;This will return an XML value containing an array of items that matches the task name I gave in Altiris. To parse into the first value of the array of items returned and get the Guid I modify the code to the following</p>

<pre><code>$TaskGuid = @((Get-ItemsByName -itemName $TaskName -Server $Server).ArrayOfItemDetails.ItemDetails)[0].Guid</code></pre>

<p>Now I have my TaskGuid value!</p>

<p>&nbsp;</p>

<p><strong>Step 2&nbsp;- Choose an Execution Name</strong></p>

<p>Looks like most execution names in the console just default to "Run $TaskName". Simple and classy. I like it.</p>

<pre><code>$ExecutionName = "Run $TaskName"</code></pre>

<p>&nbsp;</p>

<p><strong>Step 3</strong>&nbsp;<b>- Create the Input Parameters</b></p>

<p>Okay, now comes the more difficult part. I want to do this from an array of computer names right? The input parameters though expects a comma delimited string containing Guids for all of my computers!&nbsp;</p>

<p><strong>*Onset of fear begins.... immediately turns to running Get-Command*</strong></p>

<pre><code>PS C:\&gt; Get-Command *computer* -Module poshaltiris

CommandType     Name                                               Version    Source
-----------     ----                                               -------    ------
Function        Get-ComputerByNameAndDomain                        0.0.2      poshaltiris
Function        Install-AltirisAgentToComputers                    0.0.2      poshaltiris</code></pre>

<p>&nbsp;</p>

<p>Sick! What does this&nbsp;<strong>Get-ComputerByNameAndDomain&nbsp;</strong>cmdlet return!?</p>

<pre><code>PS C:\&gt; Get-ComputerByNameAndDomain -name $Env:COMPUTERNAME -domain $Env:USERDOMAIN -Server $Server

xml                            guid
---                            ----
version="1.0" encoding="utf-8" guid</code></pre>

<p>&nbsp;</p>

<p>Miracle of miracles! Okay, now this shouldn't be so bad.</p>

<pre><code>$ArrayOfComputerNames = @("Computer1","Computer2","Computer3")

[string[]]$ComputerGuids = foreach ($Computer in $ArrayOfComputerNames) {
        (Get-ComputerByNameAndDomain -name $Computer -domain $Domain -Server $Server).guid."#text"
    }</code></pre>

<p>&nbsp;</p>

<p>Now to merge that into my inputParamaters xml and call it.</p>

<pre><code>$InputParameters = @"
&lt;inputParameters&gt;
    &lt;parameter&gt;
        &lt;name&gt;@AssignedResources&lt;/name&gt;
        &lt;value&gt;$($ComputerGuids -join ",")&lt;/value&gt;
    &lt;/parameter&gt;
    &lt;parameter&gt;
        &lt;name&gt;@CompRequirements&lt;/name&gt;
        &lt;value&gt;
            &lt;minWaitTime&gt;2 minutes&lt;/minWaitTime&gt;
            &lt;maxWaitTime&gt;60 minutes&lt;/maxWaitTime&gt;
            &lt;minCompletion&gt;100 %&lt;/minCompletion&gt;
        &lt;/value&gt;
    &lt;/parameter&gt;
&lt;/inputParameters&gt;
"@

Invoke-Task -taskGuid $TaskGuid -executionName "Run $TaskName" -inputParameters $InputParameters -Server $Server</code></pre>

<p>&nbsp;</p>

<p>And now I should be able to verify and watch my task get executed from the NS console!</p>

<p>&nbsp;</p>

<p>Now I took this and built it out a bit more into a reusable function that allows you to change some of the parameters and add additional parameters with some examples&nbsp;if you want to play around with it a bit.</p>

<p>&nbsp;</p>

<p><strong>Example #1&nbsp;- with additional input parameters specified</strong></p>

<pre><code>$Computers = @("Computer 1", "Computer 2")
$TaskName = "That one task I've always wanted to run from PowerShell but was never able to until now"

$CompletionRequirements = @{
    "minWaitTime"="2 minutes"
    "maxWaitTime"="60 minutes"
    #Space here is deliberate between number and percentage. Again... couldn't find documentation on this.
    "minCompletion"="100 %"
}

$AdditionalParameters = @{
    "NEWCOMPUTERNAME" = "Hello"
}

$Server = "myserver.mydomain.com"

Invoke-TaskOnComputers -TaskName $TaskName `
                        -ComputerName $Computers `
                        -CompletionRequirements $CompletionRequirements `
                        -Server $Server -Domain $env:USERDOMAIN `
                        -AdditionalParameters $AdditionalParameters</code></pre>

<p>&nbsp;</p>

<p><strong>Example #2&nbsp;- No additional input parameters specified</strong></p>

<pre><code>$Computers = @("Computer 1", "Computer 2")
$TaskName = "That one task I've always wanted to run from PowerShell but was never able to until now"

$CompletionRequirements = @{
    "minWaitTime"="2 minutes"
    "maxWaitTime"="60 minutes"
    #Space here is deliberate between number and percentage. Again... couldn't find documentation on this.
    "minCompletion"="100 %"
}

$Server = "myserver.mydomain.com"

Invoke-TaskOnComputers -TaskName $TaskName `
                        -ComputerName $Computers `
                        -CompletionRequirements $CompletionRequirements `
                        -Server $Server -Domain $env:USERDOMAIN</code></pre>

<p>&nbsp;</p>

<p>&nbsp;</p>

<p><strong>Full Function Code (Invoke-TaskOnComputers)</strong></p>

<pre><code>Function Invoke-TaskOnComputers {

    param(
        [parameter(mandatory=$True)]
        [string]$TaskName,
        [parameter(mandatory=$True)]
        [string[]]$ComputerName,
        [parameter(mandatory=$True)]
        [Hashtable]$CompletionRequirements,
        [parameter(mandatory=$True)]
        [string]$Server,
        [string]$Domain = $env:USERDOMAIN,
        [Hashtable]$AdditionalParameters,
        #Default your Windows credentials will be used to  authenticate to the NS server.
        [pscredential]$AlternateCredential
    )

    # Getting the guid of the task from the name. Possibly better to use Get-ItemsByNameAndType for a safer experience.
    $TaskGuid = @((Get-ItemsByName -itemName $TaskName -Server $Server).ArrayOfItemDetails.ItemDetails)[0].Guid

    [string[]]$ComputerGuids = foreach ($Computer in $ComputerName) {
        (Get-ComputerByNameAndDomain -name $Computer -domain $Domain -Server $Server).guid."#text"
    }

    #Building the input parameters XML
    $InputParameters = @"
&lt;inputParameters&gt;
    &lt;parameter&gt;
        &lt;name&gt;@AssignedResources&lt;/name&gt;
        &lt;value&gt;$($ComputerGuids -join ",")&lt;/value&gt;
    &lt;/parameter&gt;
    &lt;parameter&gt;
        &lt;name&gt;@CompRequirements&lt;/name&gt;
        &lt;value&gt;
            &lt;minWaitTime&gt;$($AdditionalOptions["minWaitTime"])&lt;/minWaitTime&gt;
            &lt;maxWaitTime&gt;$($AdditionalOptions["maxWaitTime"])&lt;/maxWaitTime&gt;
            &lt;minCompletion&gt;$($AdditionalOptions["minCompletion"])&lt;/minCompletion&gt;
        &lt;/value&gt;
    &lt;/parameter&gt;
$(
        if($AdditionalParameters) {
            foreach ($Parameter in $AdditionalParameters.Keys) {
                @"
    &lt;parameter&gt;
        &lt;name&gt;$Parameter&lt;/name&gt;
        &lt;value&gt;$($AdditionalParameters[$Parameter])&lt;/value&gt;
    &lt;/parameter&gt;
"@
            }
        })
&lt;/inputParameters&gt;
"@

    Invoke-Task -taskGuid $TaskGuid -executionName "Run $TaskName" -inputParameters $InputParameters -Server $Server

}</code></pre>

<p>&nbsp;</p>
