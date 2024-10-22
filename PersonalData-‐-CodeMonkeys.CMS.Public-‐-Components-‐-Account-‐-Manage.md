Here is the Razor component for the `PersonalData.razor` page:

### Razor Component: `PersonalData.razor`

```razor
@page "/Account/Manage/PersonalData"

@inject IdentityUserAccessor UserAccessor

<PageTitle>Personal Data</PageTitle>

<StatusMessage />
<h3>Personal Data</h3>

<div class="row">
    <div class="col-md-6">
        <p>Your account contains personal data that you have given us. This page allows you to download or delete that data.</p>
        <p>
            <strong>Deleting this data will permanently remove your account, and this cannot be recovered.</strong>
        </p>
        <form action="Account/Manage/DownloadPersonalData" method="post">
            <AntiforgeryToken />
            <button class="btn btn-primary" type="submit">Download</button>
        </form>
        <p>
            <a href="Account/Manage/DeletePersonalData" class="btn btn-danger">Delete</a>
        </p>
    </div>
</div>

@code {
    [CascadingParameter]
    private HttpContext HttpContext { get; set; } = default!;

    protected override async Task OnInitializedAsync()
    {
        _ = await UserAccessor.GetRequiredUserAsync(HttpContext);
    }
}
```

### Key Features:
- **Personal Data Overview**: Explains to users that their account contains personal data and provides options to either download or delete this data.
- **Data Download**: A button that allows users to download their personal data by submitting a form to the `DownloadPersonalData` endpoint.
- **Data Deletion**: A link to delete the user's personal data, permanently removing their account.
- **Antiforgery Protection**: Includes an anti-forgery token for secure form submissions.
- **User Authentication**: Ensures that the user is authenticated before interacting with the page, using the `UserAccessor` service.

This component gives users the ability to manage their personal data, aligning with privacy standards.