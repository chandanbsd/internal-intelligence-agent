# Controllers contain no logic

## End result
A controller reads the request, calls one method and turns the result into a response. Every check, decision and rule sits in the business layer, where it can be tested without a web server. In the BFF, the method belongs to the library that calls the services.

## Snippets
```csharp
// yes
[HttpGet("{id:guid}")]
public async Task<ActionResult<ConversationResponse>> Open(Guid id, CancellationToken stop)
{
    var found = await conversations.OpenAsync(id, User.ToPerson(), stop);
    return found is null ? NotFound(new { code = "notFound" }) : Ok(found);
}

// no: a rule in the controller
if (conversation.PersonId != User.ToPerson().Id) return NotFound();
```

## Checked by
An architecture test: controllers use the business layer and never the data layer. Whether a controller still decides something is for the reviewer.

## Exceptions
None.
