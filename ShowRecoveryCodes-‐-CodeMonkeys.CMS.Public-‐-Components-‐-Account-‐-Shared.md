Here's the implementation for displaying recovery codes along with a status message, which provides the user with a warning about securing the codes:

### Code Implementation:

```razor
<StatusMessage Message="@StatusMessage" />

<h3>Recovery codes</h3>
<div class="alert alert-warning" role="alert">
    <p>
        <strong>Put these codes in a safe place.</strong>
    </p>
    <p>
        If you lose your device and don't have the recovery codes you will lose access to your account.
    </p>
</div>

<div class="row">
    <div class="col-md-12">
        @foreach (var recoveryCode in RecoveryCodes)
        {
            <div>
                <code class="recovery-code">@recoveryCode</code>
            </div>
        }
    </div>
</div>

@code {
    [Parameter]
    public string[] RecoveryCodes { get; set; } = [];

    [Parameter]
    public string? StatusMessage { get; set; }
}
```

### Key Points:

1. **StatusMessage Component**:
   - Displays a status message using a `StatusMessage` component that accepts a message parameter.

2. **Recovery Codes Section**:
   - A warning alert is displayed to remind the user to secure their recovery codes.
   - Each recovery code is shown in a `code` element for clear visibility.

3. **Parameters**:
   - `RecoveryCodes`: An array of strings containing the recovery codes.
   - `StatusMessage`: A string for displaying any additional status messages.

This structure ensures that recovery codes are presented clearly, and the user is warned about the importance of storing the codes securely.