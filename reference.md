# Reference
## Health
<details><summary><code>client.health.<a href="/src/api/resources/health/client/Client.ts">check</a>() -> Record&lt;string, string&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Liveness probe. evcloud holds no state, so live means ready.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.health.check();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `HealthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.health.<a href="/src/api/resources/health/client/Client.ts">live</a>() -> Record&lt;string, string&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Liveness probe under the Kubernetes-style path (same answer as ``/health``).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.health.live();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `HealthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.health.<a href="/src/api/resources/health/client/Client.ts">ready</a>() -> Evcloud.HealthReadyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Readiness probe: 503 with the core gateways whose credential is not set.

Optional gateways without a credential are not run by this deployment: they
are listed in ``disabled`` and do not make it unready. It does not call the
gateways, so a monitor can poll it often. Names only, no values.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.health.ready();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `HealthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Booking Locations
<details><summary><code>client.booking.locations.<a href="/src/api/resources/booking/resources/locations/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.BookingLocationOut, Evcloud.BookingLocationPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Your bookable sites, lowest id first, optionally filtered by location, party, role or origin. Pass ``pagination.end_cursor`` as ``after`` to read the next page.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.booking.locations.list({
    location_id: "LOC-AMS-01",
    limit: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.booking.locations.list({
    location_id: "LOC-AMS-01",
    limit: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.booking.ListLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.booking.locations.<a href="/src/api/resources/booking/resources/locations/client/Client.ts">create</a>({ ...params }) -> Evcloud.BookingLocationOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Opens an OCPI location for reservations. Country code and party id are stored in upper case. Retrying with the same ``Idempotency-Key`` returns the first result.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.booking.locations.create({
    "Idempotency-Key": "7d3f2a9e-5b1c-4e8a-9f0d-2c6b8e1a4f70",
    booking_location_id: "BLOC-AMS-01",
    location_id: "LOC-AMS-01",
    tariff_ids: ["TARIFF-AC-STD"],
    booking_terms: {
        early_start: 10
    },
    calendars: [{
            begin_from: "2026-10-01T00:00:00Z"
        }],
    role: "CPO",
    country_code: "NL",
    party_id: "OCP"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.booking.BookingLocationCreate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.booking.locations.<a href="/src/api/resources/booking/resources/locations/client/Client.ts">get</a>({ ...params }) -> Evcloud.BookingLocationOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One bookable site, addressed by its id and the party that owns it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.booking.locations.get({
    booking_location_id: "BLOC-AMS-01",
    country_code: "NL",
    party_id: "OCP"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.booking.GetLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.booking.locations.<a href="/src/api/resources/booking/resources/locations/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stops the site taking reservations. The site no longer appears in lists or reads.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.booking.locations.delete({
    booking_location_id: "BLOC-AMS-01",
    country_code: "NL",
    party_id: "OCP"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.booking.DeleteLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.booking.locations.<a href="/src/api/resources/booking/resources/locations/client/Client.ts">update</a>({ ...params }) -> Evcloud.BookingLocationOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Changes only the fields you send. Null clears optional objects and lists; ``location_id``, ``role``, ``origin``, ``ocpi_version`` and ``last_updated`` cannot be null.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.booking.locations.update({
    booking_location_id: "BLOC-AMS-01",
    country_code: "NL",
    party_id: "OCP",
    booking_terms: {
        early_start: 15
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.booking.BookingLocationUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Booking Bookings
<details><summary><code>client.booking.bookings.<a href="/src/api/resources/booking/resources/bookings/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.BookingOut, Evcloud.BookingPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Your reservations, lowest id first, optionally filtered by location, party, role, origin or status. Pass ``pagination.end_cursor`` as ``after`` to read the next page.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.booking.bookings.list({
    location_id: "LOC-AMS-01",
    reservation_status: "PENDING",
    limit: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.booking.bookings.list({
    location_id: "LOC-AMS-01",
    reservation_status: "PENDING",
    limit: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.booking.ListBookingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BookingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.booking.bookings.<a href="/src/api/resources/booking/resources/bookings/client/Client.ts">create</a>({ ...params }) -> Evcloud.BookingOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Records a reservation request as PENDING; reserve or reject it next. Retrying with the same ``Idempotency-Key`` returns the first result.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.booking.bookings.create({
    "Idempotency-Key": "7d3f2a9e-5b1c-4e8a-9f0d-2c6b8e1a4f70",
    booking_id: "BOOK-2026-10-03-0001",
    request_id: "REQ-2026-10-03-0001",
    location_id: "LOC-AMS-01",
    booking_tokens: [{
            uid: "04A2B3C4D5E6F7",
            type: "RFID",
            contract_id: "NL-OCP-C12345678-X"
        }],
    tariff_ids: ["TARIFF-AC-STD"],
    period: {
        start_date_time: "2026-10-03T12:00:00Z",
        end_date_time: "2026-10-03T13:00:00Z"
    },
    access_information: [{
            text: "Barrier opens with your charge card."
        }],
    authorization_reference: "AUTH-7f3c9a",
    booking_terms: {
        early_start: 10
    },
    booking_requests: [{
            request_id: "REQ-2026-10-03-0001"
        }],
    last_updated: "2026-10-03T10:00:00Z",
    role: "CPO",
    country_code: "NL",
    party_id: "OCP"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.booking.BookingCreate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BookingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.booking.bookings.<a href="/src/api/resources/booking/resources/bookings/client/Client.ts">get</a>({ ...params }) -> Evcloud.BookingOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One reservation, addressed by its id and the party that owns it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.booking.bookings.get({
    booking_id: "BOOK-2026-10-03-0001",
    country_code: "NL",
    party_id: "OCP"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.booking.GetBookingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BookingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.booking.bookings.<a href="/src/api/resources/booking/resources/bookings/client/Client.ts">update</a>({ ...params }) -> Evcloud.BookingOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Changes only the fields you send; the status changes only through the status actions. Null clears optional objects and lists; required fields cannot be null.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.booking.bookings.update({
    booking_id: "BOOK-2026-10-03-0001",
    country_code: "NL",
    party_id: "OCP",
    period: {
        start_date_time: "2026-10-03T12:00:00Z",
        end_date_time: "2026-10-03T13:05:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.booking.BookingUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BookingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.booking.bookings.<a href="/src/api/resources/booking/resources/bookings/client/Client.ts">cancel</a>({ ...params }) -> Evcloud.BookingOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Moves a PENDING or RESERVED reservation to CANCELED. The body is optional: send an OCPI ``canceled`` object to record why.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.booking.bookings.cancel({
    "Idempotency-Key": "7d3f2a9e-5b1c-4e8a-9f0d-2c6b8e1a4f70",
    booking_id: "BOOK-2026-10-03-0001",
    country_code: "NL",
    party_id: "OCP"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.booking.CancelBooking` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BookingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.booking.bookings.<a href="/src/api/resources/booking/resources/bookings/client/Client.ts">fail</a>({ ...params }) -> Evcloud.BookingOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Moves a PENDING or RESERVED reservation to FAILED, e.g. when the charger could not hold the slot.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.booking.bookings.fail({
    "Idempotency-Key": "7d3f2a9e-5b1c-4e8a-9f0d-2c6b8e1a4f70",
    booking_id: "BOOK-2026-10-03-0001",
    country_code: "NL",
    party_id: "OCP"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.booking.FailBookingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BookingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.booking.bookings.<a href="/src/api/resources/booking/resources/bookings/client/Client.ts">fulfill</a>({ ...params }) -> Evcloud.BookingOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Moves a RESERVED reservation to FULFILLED once the driver used it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.booking.bookings.fulfill({
    "Idempotency-Key": "7d3f2a9e-5b1c-4e8a-9f0d-2c6b8e1a4f70",
    booking_id: "BOOK-2026-10-03-0001",
    country_code: "NL",
    party_id: "OCP"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.booking.FulfillBookingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BookingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.booking.bookings.<a href="/src/api/resources/booking/resources/bookings/client/Client.ts">noShow</a>({ ...params }) -> Evcloud.BookingOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Moves a RESERVED reservation to NO_SHOW when the driver did not arrive.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.booking.bookings.noShow({
    "Idempotency-Key": "7d3f2a9e-5b1c-4e8a-9f0d-2c6b8e1a4f70",
    booking_id: "BOOK-2026-10-03-0001",
    country_code: "NL",
    party_id: "OCP"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.booking.NoShowBookingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BookingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.booking.bookings.<a href="/src/api/resources/booking/resources/bookings/client/Client.ts">reject</a>({ ...params }) -> Evcloud.BookingOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Declines a PENDING reservation request: it moves to REJECTED.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.booking.bookings.reject({
    "Idempotency-Key": "7d3f2a9e-5b1c-4e8a-9f0d-2c6b8e1a4f70",
    booking_id: "BOOK-2026-10-03-0001",
    country_code: "NL",
    party_id: "OCP"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.booking.RejectBookingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BookingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.booking.bookings.<a href="/src/api/resources/booking/resources/bookings/client/Client.ts">reserve</a>({ ...params }) -> Evcloud.BookingOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Accepts a PENDING reservation request: it moves to RESERVED.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.booking.bookings.reserve({
    "Idempotency-Key": "7d3f2a9e-5b1c-4e8a-9f0d-2c6b8e1a4f70",
    booking_id: "BOOK-2026-10-03-0001",
    country_code: "NL",
    party_id: "OCP"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.booking.ReserveBookingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BookingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Booking Health
<details><summary><code>client.booking.health.<a href="/src/api/resources/booking/resources/health/client/Client.ts">get</a>() -> Evcloud.HealthOk</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns ``{"status": "ok"}`` when the booking service is up.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.booking.health.get();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `HealthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Cpo AuthProviders
<details><summary><code>client.cpo.authProviders.<a href="/src/api/resources/cpo/resources/authProviders/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.AuthProviderOut, Evcloud.AuthProviderPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Partners asked for a live verdict on every Authorize of the tokens that point at them. Soft-deleted ones are left out unless ``include_deleted``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.cpo.authProviders.list({
    offset: 0,
    limit: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.cpo.authProviders.list({
    offset: 0,
    limit: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.ListAuthProvidersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthProvidersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.authProviders.<a href="/src/api/resources/cpo/resources/authProviders/client/Client.ts">create</a>({ ...params }) -> Evcloud.AuthProviderOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Registers a partner endpoint that authorizes tokens in real time. Its ``id`` is the ``provider_id`` you set on those tokens.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.authProviders.create({
    provider_slug: "hubject",
    name: "Hubject (lab)",
    kind: "roaming",
    realtime_url: "https://partner.example/realtime"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.AuthProviderCreate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthProvidersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.authProviders.<a href="/src/api/resources/cpo/resources/authProviders/client/Client.ts">get</a>({ ...params }) -> Evcloud.AuthProviderOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. One partner by ``id``, soft-deleted included.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.authProviders.get({
    provider_id: 3
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.GetAuthProvidersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthProvidersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.authProviders.<a href="/src/api/resources/cpo/resources/authProviders/client/Client.ts">update</a>({ ...params }) -> Evcloud.AuthProviderOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Enable or disable it, change its ``realtime_url``, ``headers`` or secret ``auth_header`` (null removes it), or soft-delete it with ``deleted_at``, which unlinks its tokens. Tokens of a disabled partner answer Invalid.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.authProviders.update({
    provider_id: 3,
    enabled: false
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.AuthProviderUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthProvidersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.authProviders.<a href="/src/api/resources/cpo/resources/authProviders/client/Client.ts">listTokens</a>({ ...params }) -> core.Page&lt;Evcloud.GatewayToken, Evcloud.GatewayTokenPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. The live tokens whose ``provider_id`` is this partner.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.cpo.authProviders.listTokens({
    provider_id: 3,
    offset: 0,
    limit: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.cpo.authProviders.listTokens({
    provider_id: 3,
    offset: 0,
    limit: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.ListTokensAuthProvidersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthProvidersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Cpo Cdrs
<details><summary><code>client.cpo.cdrs.<a href="/src/api/resources/cpo/resources/cdrs/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.CdrOut, Evcloud.CdrPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Charge detail records produced from charger traffic, newest start first, optionally within a time window.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.cpo.cdrs.list({
    charge_point_id: "CP-AMS-001",
    date_from: "2026-09-30T00:00:00Z",
    date_to: "2026-10-01T00:00:00Z",
    limit: 50,
    offset: 0
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.cpo.cdrs.list({
    charge_point_id: "CP-AMS-001",
    date_from: "2026-09-30T00:00:00Z",
    date_to: "2026-10-01T00:00:00Z",
    limit: 50,
    offset: 0
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.ListCdrsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CdrsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.cdrs.<a href="/src/api/resources/cpo/resources/cdrs/client/Client.ts">get</a>({ ...params }) -> Evcloud.CdrOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One CDR by OCPI id. If two parties use the same id, pass ``country_code`` and ``party_id`` (409 otherwise).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.cdrs.get({
    cdr_id: "CDR-2026-09-30-0001",
    country_code: "NL",
    party_id: "OCP"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.GetCdrsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CdrsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Cpo ChargePoints
<details><summary><code>client.cpo.chargePoints.<a href="/src/api/resources/cpo/resources/chargePoints/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.ChargePointOut, Evcloud.ChargePointPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Your chargers, sorted by OCPP identity. Online state, heartbeat and firmware come from the chargers themselves.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.cpo.chargePoints.list({
    is_online: true,
    limit: 50,
    offset: 0
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.cpo.chargePoints.list({
    is_online: true,
    limit: 50,
    offset: 0
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.ListChargePointsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargePointsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.chargePoints.<a href="/src/api/resources/cpo/resources/chargePoints/client/Client.ts">create</a>({ ...params }) -> Evcloud.ChargePointCreatedOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Registers a charger. It starts offline. The gateway refuses its connection until the charger is registered with the gateway; ``gateway_registered`` says whether it already is. 409 if the OCPP identity is taken.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.chargePoints.create({
    charge_point_id: "CP-AMS-001",
    ocpp_version: "ocpp2.0.1",
    charge_point_vendor: "ABB",
    charge_point_model: "Terra AC W22",
    location_id: 12,
    max_power_kw: 22,
    connector_count: 2,
    is_roaming: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.ChargePointCreate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargePointsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.chargePoints.<a href="/src/api/resources/cpo/resources/chargePoints/client/Client.ts">streamEvents</a>({ ...params }) -> core.Stream&lt;Evcloud.LiveEvent&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Server-Sent Events: every EVSE status and connector change of your workspace, as it is committed. Changes only: open the stream first, then read the current state from the list routes, and drop a listed object older (``last_updated``) than an event already received.

Filters narrow the stream and combine: ``location_id`` (one Location), ``location_id`` + ``evse_uid`` (one EVSE; a uid is unique within its Location only, so ``evse_uid`` alone is 422), ``charge_point_id`` (the EVSEs placed on that charge point when the stream opens; 404 when it is not in your workspace).

Frames: ``retry: 3000`` first; then ``event: evse_status`` or ``event: connector``, ``id: <CloudEvent id>`` and ``data: <CloudEvent JSON>`` (an OCPI 2.3.0 EVSE or Connector in ``data``). ``event: resync`` means events may have been missed: reload the state. A ``: ping`` comment comes after 15 s without a frame. The server may end the stream: reconnect. 503 with ``Retry-After`` when the gateway's live events are switched off, its event bus is down or its stream cap is reached, and when this server already relays its maximum of open streams: retry later, or poll the list routes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const response = await client.cpo.chargePoints.streamEvents();
for await (const item of response) {
    console.log(item);
}

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.StreamEventsChargePointsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargePointsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.chargePoints.<a href="/src/api/resources/cpo/resources/chargePoints/client/Client.ts">get</a>({ ...params }) -> Evcloud.ChargePointOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One charger by its OCPP identity.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.chargePoints.get({
    charge_point_id: "CP-AMS-001"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.GetChargePointsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargePointsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.chargePoints.<a href="/src/api/resources/cpo/resources/chargePoints/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes the charger with its EVSEs and connectors. Refused with 409 while charging sessions reference it, because that would erase their history.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.chargePoints.delete({
    charge_point_id: "CP-AMS-001"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.DeleteChargePointsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargePointsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.chargePoints.<a href="/src/api/resources/cpo/resources/chargePoints/client/Client.ts">update</a>({ ...params }) -> Evcloud.ChargePointOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Changes only the fields sent; send null to clear a field. Send ``expected_revision`` to have the update refused with 409 if the charger changed since you read it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.chargePoints.update({
    charge_point_id: "CP-AMS-001",
    body: {
        location_id: 13,
        expected_revision: 1
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.UpdateChargePointsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargePointsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.chargePoints.<a href="/src/api/resources/cpo/resources/chargePoints/client/Client.ts">save</a>({ ...params }) -> Evcloud.ChargerSaveOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Applies the charger, its EVSEs and its connectors in one transaction, so a charger is published complete or not at all. Any failure leaves everything as it was.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.chargePoints.save({
    charge_point_id: "CP-AMS-001",
    body: {
        charge_point: {
            is_roaming: true
        },
        connectors: [{
                id: 34,
                patch: {
                    max_amperage: 32
                }
            }]
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.SaveChargePointsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargePointsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.chargePoints.<a href="/src/api/resources/cpo/resources/chargePoints/client/Client.ts">issueStationCertificate</a>({ ...params }) -> Evcloud.StationCertificateOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Signs a new client certificate for the charger with the station CA and pins it, moving the charger to security profile 3 (the entry is created if there is none). A re-issue replaces the previous pin. The private key is in the answer only: it is not stored. 503 when this deployment has no CA key. Send ``Idempotency-Key`` to retry safely.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.chargePoints.issueStationCertificate({
    charge_point_id: "CP-AMS-001",
    body: {
        ocpp_version: "ocpp1.6",
        days: 30
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.IssueStationCertificateChargePointsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargePointsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.chargePoints.<a href="/src/api/resources/cpo/resources/chargePoints/client/Client.ts">saveSetup</a>({ ...params }) -> Evcloud.ChargerSaveOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login, except that EV Cloud Studio may send it for any workspace member, who can edit chargers there. Applies the charger, its EVSEs and its connectors in one transaction: any failure changes nothing. Each part takes the body of its own update and changes only the fields sent, so sending the same setup again leaves the same state. ``is_roaming`` is applied last, so its checks see the EVSEs and connectors of this request. 404 if an EVSE or connector is not this charger's.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.chargePoints.saveSetup({
    charge_point_id: "CP-AMS-001",
    body: {
        charge_point: {
            location_id: 12,
            access_mode: "PUBLIC",
            pricing: "TARIFF",
            is_roaming: true
        },
        evses: [{
                id: 101,
                patch: {
                    location_id: "LOC-AMS-01"
                }
            }],
        connectors: [{
                id: 201,
                patch: {
                    max_voltage: 400,
                    max_amperage: 32
                }
            }]
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.SaveSetupChargePointsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargePointsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.chargePoints.<a href="/src/api/resources/cpo/resources/chargePoints/client/Client.ts">listCdrs</a>({ ...params }) -> core.Page&lt;Evcloud.CdrOut, Evcloud.CdrPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

CDRs of sessions on the charger, newest start first, optionally within a time window. 404 if the charger does not exist.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.cpo.chargePoints.listCdrs({
    charge_point_id: "CP-AMS-001",
    date_from: "2026-09-30T00:00:00Z",
    date_to: "2026-10-01T00:00:00Z",
    limit: 50,
    offset: 0
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.cpo.chargePoints.listCdrs({
    charge_point_id: "CP-AMS-001",
    date_from: "2026-09-30T00:00:00Z",
    date_to: "2026-10-01T00:00:00Z",
    limit: 50,
    offset: 0
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.ListCdrsChargePointsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargePointsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.chargePoints.<a href="/src/api/resources/cpo/resources/chargePoints/client/Client.ts">listConnectors</a>({ ...params }) -> core.Page&lt;Evcloud.CpoConnectorOut, Evcloud.ConnectorPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The charger's connectors. 404 if the charger does not exist.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.cpo.chargePoints.listConnectors({
    charge_point_id: "CP-AMS-001",
    limit: 50,
    offset: 0
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.cpo.chargePoints.listConnectors({
    charge_point_id: "CP-AMS-001",
    limit: 50,
    offset: 0
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.ListConnectorsChargePointsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargePointsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.chargePoints.<a href="/src/api/resources/cpo/resources/chargePoints/client/Client.ts">listEvses</a>({ ...params }) -> core.Page&lt;Evcloud.CpoEvseOut, Evcloud.EvsePage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The charger's EVSEs. 404 if the charger does not exist.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.cpo.chargePoints.listEvses({
    charge_point_id: "CP-AMS-001",
    limit: 50,
    offset: 0
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.cpo.chargePoints.listEvses({
    charge_point_id: "CP-AMS-001",
    limit: 50,
    offset: 0
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.ListEvsesChargePointsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargePointsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.chargePoints.<a href="/src/api/resources/cpo/resources/chargePoints/client/Client.ts">listSessions</a>({ ...params }) -> core.Page&lt;Evcloud.SessionOut, Evcloud.SessionPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Charging sessions on the charger, newest start first, optionally within a time window. 404 if the charger does not exist.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.cpo.chargePoints.listSessions({
    charge_point_id: "CP-AMS-001",
    date_from: "2026-09-30T00:00:00Z",
    date_to: "2026-10-01T00:00:00Z",
    limit: 50,
    offset: 0
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.cpo.chargePoints.listSessions({
    charge_point_id: "CP-AMS-001",
    date_from: "2026-09-30T00:00:00Z",
    date_to: "2026-10-01T00:00:00Z",
    limit: 50,
    offset: 0
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.ListSessionsChargePointsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargePointsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Cpo Connectors
<details><summary><code>client.cpo.connectors.<a href="/src/api/resources/cpo/resources/connectors/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.CpoConnectorOut, Evcloud.ConnectorPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Your connectors, newest first, optionally of one EVSE or charger.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.cpo.connectors.list({
    charge_point_id: "CP-AMS-001",
    limit: 50,
    offset: 0
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.cpo.connectors.list({
    charge_point_id: "CP-AMS-001",
    limit: 50,
    offset: 0
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.ListConnectorsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConnectorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.connectors.<a href="/src/api/resources/cpo/resources/connectors/client/Client.ts">create</a>({ ...params }) -> Evcloud.CpoConnectorOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Adds a connector to one of your EVSEs; the charger, OCPI EVSE uid and OCPP version are copied from the EVSE. 409 if the EVSE is partner data.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.connectors.create({
    evse_db_id: 101,
    connector_id: 1,
    evse_type_connector_id: 1,
    ocpi_connector_id: "1",
    standard: "IEC_62196_T2",
    format: "SOCKET",
    power_type: "AC_3_PHASE",
    max_voltage: 400,
    max_amperage: 32,
    max_electric_power: 22000
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.ConnectorCreate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConnectorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.connectors.<a href="/src/api/resources/cpo/resources/connectors/client/Client.ts">get</a>({ ...params }) -> Evcloud.CpoConnectorOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One connector by its ``id``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.connectors.get({
    connector_db_id: 201
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.GetConnectorsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConnectorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.connectors.<a href="/src/api/resources/cpo/resources/connectors/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes the connector; charging history keeps its sessions. Connectors of partner EVSEs are read-only (409).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.connectors.delete({
    connector_db_id: 201
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.DeleteConnectorsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConnectorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.connectors.<a href="/src/api/resources/cpo/resources/connectors/client/Client.ts">update</a>({ ...params }) -> Evcloud.CpoConnectorOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Changes only the fields sent; send null to clear a field. Connectors of partner EVSEs are read-only (409).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.connectors.update({
    connector_db_id: 201,
    body: {
        max_electric_power: 11000
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.UpdateConnectorsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConnectorsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Cpo Evses
<details><summary><code>client.cpo.evses.<a href="/src/api/resources/cpo/resources/evses/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.CpoEvseOut, Evcloud.EvsePage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Your live EVSEs, newest first, optionally of one location or charger.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.cpo.evses.list({
    charge_point_id: "CP-AMS-001",
    limit: 50,
    offset: 0
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.cpo.evses.list({
    charge_point_id: "CP-AMS-001",
    limit: 50,
    offset: 0
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.ListEvsesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EvsesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.evses.<a href="/src/api/resources/cpo/resources/evses/client/Client.ts">create</a>({ ...params }) -> Evcloud.CpoEvseOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Adds an EVSE to one of your chargers. Set ``location_id`` and ``evse_uid`` so its connectors can be priced and roaming commands reach it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.evses.create({
    charge_point_id: "CP-AMS-001",
    evse_type_id: 1,
    evse_uid: "NL*OCP*E1001*1",
    evse_id: "NL*OCP*E1001*1",
    location_id: "LOC-AMS-01",
    capabilities: ["RFID_READER", "REMOTE_START_STOP_CAPABLE"]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.EvseCreate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EvsesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.evses.<a href="/src/api/resources/cpo/resources/evses/client/Client.ts">get</a>({ ...params }) -> Evcloud.CpoEvseOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One live EVSE by its ``id``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.evses.get({
    id: 101
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.GetEvsesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EvsesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.evses.<a href="/src/api/resources/cpo/resources/evses/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Removes the EVSE from reads and ends the tariff links on its connectors. Its id stays reserved.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.evses.delete({
    id: 101
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.DeleteEvsesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EvsesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.evses.<a href="/src/api/resources/cpo/resources/evses/client/Client.ts">update</a>({ ...params }) -> Evcloud.CpoEvseOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Changes only the fields sent; send null to clear a field. Guard it with ``expected_revision`` to avoid overwriting someone else's change.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.evses.update({
    id: 101,
    body: {
        floor_level: "-1",
        expected_revision: 1
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.UpdateEvsesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EvsesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Cpo Health
<details><summary><code>client.cpo.health.<a href="/src/api/resources/cpo/resources/health/client/Client.ts">get</a>() -> Evcloud.HealthOk</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Answers ``ok`` when the CPO service is up; 502 or 504 when it is not.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.health.get();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `HealthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Cpo Locations
<details><summary><code>client.cpo.locations.<a href="/src/api/resources/cpo/resources/locations/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.CpoLocationOut, Evcloud.CpoLocationPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Your locations and those received from roaming partners, most recently changed first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.cpo.locations.list({
    publish: true,
    limit: 50,
    offset: 0
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.cpo.locations.list({
    publish: true,
    limit: 50,
    offset: 0
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.ListLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.locations.<a href="/src/api/resources/cpo/resources/locations/client/Client.ts">create</a>({ ...params }) -> Evcloud.CpoLocationOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a location under your OCPI party. A location id is never reused, even after the location is deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.locations.create({
    location_id: "LOC-AMS-01",
    name: "Amsterdam depot",
    address: "Stationsplein 1",
    city: "Amsterdam",
    postal_code: "1012AB",
    country: "NLD",
    coordinates: {
        latitude: "52.37310",
        longitude: "4.88970"
    },
    time_zone: "Europe/Amsterdam",
    parking_type: "PARKING_LOT",
    facilities: ["TRAIN_STATION"],
    publish: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.LocationCreate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.locations.<a href="/src/api/resources/cpo/resources/locations/client/Client.ts">get</a>({ ...params }) -> Evcloud.CpoLocationOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One location by OCPI id. If two parties use the same id, pass ``country_code`` and ``party_id`` (409 otherwise).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.locations.get({
    location_id: "LOC-AMS-01"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.GetLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.locations.<a href="/src/api/resources/cpo/resources/locations/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Removes one of your locations from reads; its OCPI id stays reserved. Partner locations are read-only (409).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.locations.delete({
    location_id: "LOC-AMS-01"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.DeleteLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.locations.<a href="/src/api/resources/cpo/resources/locations/client/Client.ts">update</a>({ ...params }) -> Evcloud.CpoLocationOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Changes only the fields sent; send null to clear a field. Guard it with ``expected_revision`` to avoid overwriting someone else's change. Partner locations are read-only (409).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.locations.update({
    location_id: "LOC-AMS-01",
    publish: false,
    expected_revision: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.LocationPatch` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Cpo OcpiChargingProfiles
<details><summary><code>client.cpo.ocpiChargingProfiles.<a href="/src/api/resources/cpo/resources/ocpiChargingProfiles/client/Client.ts">getActive</a>({ ...params }) -> Evcloud.OcpiCommandResponseOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Asks the session's charger for the schedule it applies over the next ``duration`` seconds (OCPI 2.2.1 and later). Answers the OCPI CommandResponse: ``ACCEPTED`` with the ``tracking_id`` to poll, or ``REJECTED``, ``NOT_SUPPORTED`` or ``UNKNOWN_SESSION`` as a 200.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.ocpiChargingProfiles.getActive({
    ocpi_version: "v221",
    session_id: "12345",
    duration: 3600
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.GetActiveOcpiChargingProfilesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OcpiChargingProfilesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.ocpiChargingProfiles.<a href="/src/api/resources/cpo/resources/ocpiChargingProfiles/client/Client.ts">set</a>({ ...params }) -> Evcloud.OcpiCommandResponseOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Sends the profile to the session's charger as ``SET_CHARGING_PROFILE`` (OCPI 2.2.1 and later). With ``ACCEPTED`` the answer's ``timeout`` is how many seconds the charger's result may take. Answers the OCPI CommandResponse: ``ACCEPTED`` with the ``tracking_id`` to poll, or ``REJECTED``, ``NOT_SUPPORTED`` or ``UNKNOWN_SESSION`` as a 200.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.ocpiChargingProfiles.set({
    ocpi_version: "v221",
    session_id: "12345",
    charging_profile: {
        charging_rate_unit: "W",
        start_date_time: "2026-09-16T18:00:00Z",
        charging_profile_period: [{
                start_period: 0,
                limit: 11000
            }]
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.SetOcpiChargingProfile` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OcpiChargingProfilesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.ocpiChargingProfiles.<a href="/src/api/resources/cpo/resources/ocpiChargingProfiles/client/Client.ts">clear</a>({ ...params }) -> Evcloud.OcpiCommandResponseOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Removes the profile from the session's charger as ``CLEAR_CHARGING_PROFILE`` (OCPI 2.2.1 and later). Answers the OCPI CommandResponse: ``ACCEPTED`` with the ``tracking_id`` to poll, or ``REJECTED``, ``NOT_SUPPORTED`` or ``UNKNOWN_SESSION`` as a 200.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.ocpiChargingProfiles.clear({
    ocpi_version: "v221",
    session_id: "12345"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.ClearOcpiChargingProfilesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `OcpiChargingProfilesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Cpo PushNotes
<details><summary><code>client.cpo.pushNotes.<a href="/src/api/resources/cpo/resources/pushNotes/client/Client.ts">resend</a>({ ...params }) -> Evcloud.PushNoteResentOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Puts a refused note back on its object's inbox, where it is rebuilt from the current records and pushed again. 404 if the note was not refused, is gone, or belongs to another workspace. Send ``Idempotency-Key`` to retry safely.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.pushNotes.resend({
    note_id: "topic-sessions-4821"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.ResendPushNotesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PushNotesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.pushNotes.<a href="/src/api/resources/cpo/resources/pushNotes/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Removes a note from its queue (waiting) or archive (refused), so it is never pushed. 404 if the note is gone or belongs to another workspace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.pushNotes.delete({
    note_id: "topic-sessions-4821"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.DeletePushNotesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PushNotesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Cpo Sessions
<details><summary><code>client.cpo.sessions.<a href="/src/api/resources/cpo/resources/sessions/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.SessionOut, Evcloud.SessionPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Charging sessions recorded from charger traffic, newest start first, optionally within a time window.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.cpo.sessions.list({
    status: "COMPLETED",
    date_from: "2026-09-30T00:00:00Z",
    date_to: "2026-10-01T00:00:00Z",
    limit: 50,
    offset: 0
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.cpo.sessions.list({
    status: "COMPLETED",
    date_from: "2026-09-30T00:00:00Z",
    date_to: "2026-10-01T00:00:00Z",
    limit: 50,
    offset: 0
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.ListSessionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SessionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.sessions.<a href="/src/api/resources/cpo/resources/sessions/client/Client.ts">streamEvents</a>({ ...params }) -> core.Stream&lt;Evcloud.LiveEvent&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Server-Sent Events: every Session change of your workspace, as it is committed. ``location_id``, ``charge_point_id`` and ``session_id`` narrow it together (404 when ``charge_point_id`` is not a charger of your workspace). Changes only: open the stream first, then read the current state from the list routes.

Frames: ``retry: 3000`` first; then one frame per change (``event``, ``id``, ``data``), ``event: resync`` when events may have been missed (reload the state), and a ``: ping`` comment after 15 s without a frame. The server may end the stream: reconnect. 503 with ``Retry-After`` when the gateway's live events are switched off, its event bus is down or its stream cap is reached, and when this server already relays its maximum of open streams: retry later, or poll the list routes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const response = await client.cpo.sessions.streamEvents();
for await (const item of response) {
    console.log(item);
}

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.StreamEventsSessionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SessionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.sessions.<a href="/src/api/resources/cpo/resources/sessions/client/Client.ts">get</a>({ ...params }) -> Evcloud.SessionOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One session by OCPI id. If two parties use the same id, pass ``country_code`` and ``party_id`` (409 otherwise).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.sessions.get({
    session_id: "S-2026-09-30-0001"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.GetSessionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SessionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.sessions.<a href="/src/api/resources/cpo/resources/sessions/client/Client.ts">getCdr</a>({ ...params }) -> Evcloud.CdrOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The CDR that billed the session. 404 if the session does not exist or has no CDR yet.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.sessions.getCdr({
    session_id: "S-2026-09-30-0001"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.GetCdrSessionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SessionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Cpo Tariffs
<details><summary><code>client.cpo.tariffs.<a href="/src/api/resources/cpo/resources/tariffs/client/Client.ts">listAssignments</a>({ ...params }) -> core.Page&lt;Evcloud.TariffAssignmentOut, Evcloud.TariffAssignmentPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Which tariff each of your chargers uses, newest first. A charger uses one tariff at a time. Ended assignments are history, returned with ``include_deleted``. ``date_from`` and ``date_to`` filter on when the charger started using the tariff.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.cpo.tariffs.listAssignments({
    charge_point_id: "CP-AMS-001",
    limit: 50,
    offset: 0
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.cpo.tariffs.listAssignments({
    charge_point_id: "CP-AMS-001",
    limit: 50,
    offset: 0
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.ListAssignmentsTariffsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TariffsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.tariffs.<a href="/src/api/resources/cpo/resources/tariffs/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.CpoTariffOut, Evcloud.TariffPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Your live tariffs, most recently changed first. ``date_from`` and ``date_to`` filter on ``last_updated``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.cpo.tariffs.list({
    currency: "EUR",
    limit: 50,
    offset: 0
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.cpo.tariffs.list({
    currency: "EUR",
    limit: 50,
    offset: 0
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.ListTariffsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TariffsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.tariffs.<a href="/src/api/resources/cpo/resources/tariffs/client/Client.ts">create</a>({ ...params }) -> Evcloud.CpoTariffOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a tariff under your OCPI party. The id of a deleted tariff brings that tariff back as the body describes it. ``is_roaming`` marks it for roaming partners. Assign it to chargers with ``POST /cpo/tariffs/{tariff_id}/assign``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.tariffs.create({
    tariff_id: "TARIFF-AC-STD",
    country_code: "NL",
    party_id: "OCP",
    currency: "EUR",
    type: "REGULAR",
    elements: [{
            price_components: [{
                    type: "ENERGY",
                    price: "0.35",
                    step_size: 1
                }]
        }],
    ocpi_version: "2.3.0"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.TariffCreate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TariffsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.tariffs.<a href="/src/api/resources/cpo/resources/tariffs/client/Client.ts">get</a>({ ...params }) -> Evcloud.CpoTariffOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One tariff by OCPI id. If two parties use the same id, pass ``country_code`` and ``party_id`` (409 otherwise).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.tariffs.get({
    tariff_id: "TARIFF-AC-STD"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.GetTariffsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TariffsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.tariffs.<a href="/src/api/resources/cpo/resources/tariffs/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Removes the tariff from reads; the chargers that use it stop using it. Sessions already started keep their price.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.tariffs.delete({
    tariff_id: "TARIFF-AC-STD"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.DeleteTariffsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TariffsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.tariffs.<a href="/src/api/resources/cpo/resources/tariffs/client/Client.ts">update</a>({ ...params }) -> Evcloud.CpoTariffOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Changes only the fields sent; send null to clear an optional field. ``currency``, ``elements``, ``p2p_preset`` and ``is_roaming`` cannot be cleared. ``expected_revision`` refuses a lost update with 409. Sessions already started keep their price.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.tariffs.update({
    tariff_id: "TARIFF-AC-STD",
    elements: [{
            price_components: [{
                    type: "ENERGY",
                    price: "0.39",
                    step_size: 1
                }]
        }],
    expected_revision: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.TariffPatch` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TariffsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.tariffs.<a href="/src/api/resources/cpo/resources/tariffs/client/Client.ts">assign</a>({ ...params }) -> Evcloud.TariffAssignmentOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Makes one charger use this tariff; a charger uses one tariff at a time. A charger already on this tariff gets its assignment back unchanged. A charger on another tariff is refused with 409 unless ``replace`` is true, which ends that assignment. Sessions already started keep their price.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.tariffs.assign({
    tariff_id: "TARIFF-AC-STD",
    charge_point_id: "CP-AMS-001"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.TariffAssignmentCreate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TariffsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.tariffs.<a href="/src/api/resources/cpo/resources/tariffs/client/Client.ts">unassign</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Ends the charger's assignment to this tariff; it stays as history. 404 when the charger does not use this tariff. Sessions already started keep their price.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.tariffs.unassign({
    tariff_id: "TARIFF-AC-STD",
    charge_point_id: "CP-AMS-001"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.TariffUnassignment` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TariffsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Cpo Tokens
<details><summary><code>client.cpo.tokens.<a href="/src/api/resources/cpo/resources/tokens/client/Client.ts">create</a>({ ...params }) -> Evcloud.GatewayToken</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Adds a card or idTag the chargers of this workspace accept.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.tokens.create({
    body: {
        id_token: "ABC123"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.CreateTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.tokens.<a href="/src/api/resources/cpo/resources/tokens/client/Client.ts">lookup</a>({ ...params }) -> Evcloud.GatewayToken</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. One token by the idTag a charger logged or the printed card number. Give exactly one of ``id_token`` or ``card_number``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.tokens.lookup({
    card_number: "NL-OCP-000123"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.LookupTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.tokens.<a href="/src/api/resources/cpo/resources/tokens/client/Client.ts">get</a>({ ...params }) -> Evcloud.GatewayToken</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. One card or idTag of this workspace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.tokens.get({
    token_id: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.GetTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.tokens.<a href="/src/api/resources/cpo/resources/tokens/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Soft-deletes the token, or removes it with ``hard=true``. Chargers that accepted the card are told to clear their cache.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.tokens.delete({
    token_id: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.DeleteTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.tokens.<a href="/src/api/resources/cpo/resources/tokens/client/Client.ts">update</a>({ ...params }) -> Evcloud.GatewayToken</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Changes only the fields sent.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.tokens.update({
    token_id: 1,
    body: {
        description: "Depot"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.UpdateTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.tokens.<a href="/src/api/resources/cpo/resources/tokens/client/Client.ts">activate</a>({ ...params }) -> Evcloud.GatewayToken</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Makes an unused card usable, optionally until ``valid_until``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.tokens.activate({
    token_id: 1,
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.ActivateTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.tokens.<a href="/src/api/resources/cpo/resources/tokens/client/Client.ts">block</a>({ ...params }) -> Evcloud.GatewayToken</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Chargers refuse the card from now on; ``reason`` is recorded.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.tokens.block({
    token_id: 1,
    body: {
        reason: "lost"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.BlockTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.tokens.<a href="/src/api/resources/cpo/resources/tokens/client/Client.ts">unblock</a>({ ...params }) -> Evcloud.GatewayToken</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Chargers accept the card again.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.tokens.unblock({
    token_id: 1,
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.UnblockTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cpo.tokens.<a href="/src/api/resources/cpo/resources/tokens/client/Client.ts">reprovision</a>({ ...params }) -> Evcloud.GatewayToken</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Puts a new ``id_token`` on the same token, for a lost or reissued card.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.cpo.tokens.reprovision({
    token_id: 1,
    body: {
        id_token: "DEF456"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.cpo.ReprovisionTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Emsp Health
<details><summary><code>client.emsp.health.<a href="/src/api/resources/emsp/resources/health/client/Client.ts">get</a>() -> Evcloud.HealthOk</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Answers ``{"status": "ok"}`` when the eMSP gateway is reachable.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.health.get();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `HealthClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Emsp Locations
<details><summary><code>client.emsp.locations.<a href="/src/api/resources/emsp/resources/locations/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.EmspLocationOut, Evcloud.EmspLocationPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Your own OCPP chargers and roaming CPOs' locations, filtered by area, text, CPO, connector, power, facilities, parking type and last update (date_from/date_to), optionally scoped to a network. Each row carries a stable ``uid`` and its ``source`` (``OWN_OCPP`` or ``PARTNER_OCPI``).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.emsp.locations.list({
    limit: 50,
    lat: 52.37,
    lon: 4.89,
    radius_km: 5,
    availability: true,
    min_power: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.emsp.locations.list({
    limit: 50,
    lat: 52.37,
    lon: 4.89,
    radius_km: 5,
    availability: true,
    min_power: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.ListLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.locations.<a href="/src/api/resources/emsp/resources/locations/client/Client.ts">checkAvailability</a>({ ...params }) -> Evcloud.AvailabilityPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Free and total EVSEs per location. Unknown or out-of-scope ids are left out.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.locations.checkAvailability({
    location_ids: ["LOC-AMS-001", "LOC-AMS-002"]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.AvailabilityRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.locations.<a href="/src/api/resources/emsp/resources/locations/client/Client.ts">cluster</a>({ ...params }) -> Evcloud.ClusterPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated: use ``GET /emsp/locations/map``. Kept for one minor version. Groups locations into grid cells sized for the zoom level. A cell lists its location ids when it holds 20 or fewer.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.locations.cluster({
    zoom_level: 7,
    bounding_box: "3.3,50.7,7.2,53.6"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.ClusterLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.locations.<a href="/src/api/resources/emsp/resources/locations/client/Client.ts">listFacilities</a>({ ...params }) -> Evcloud.FacilityPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Each OCPI facility present, with how many locations have it, most common first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.locations.listFacilities({
    network_id: 21
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.ListFacilitiesLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.locations.<a href="/src/api/resources/emsp/resources/locations/client/Client.ts">map</a>({ ...params }) -> Evcloud.MapPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Pins (up to 500 location summaries) when ``zoom`` >= 13 or the box holds 500 locations or fewer; otherwise clusters on web-mercator tiles. ``tile_versions`` change when a tile's content changes. Answers are cached for a few seconds per workspace and query.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.locations.map({
    bbox: "4.7,52.2,5.0,52.5",
    zoom: 11,
    available_only: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.MapLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.locations.<a href="/src/api/resources/emsp/resources/locations/client/Client.ts">search</a>({ ...params }) -> Evcloud.LocationList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Text search on name, address and city (``q``), EVSE id lookup (``evse_id``, as printed on the QR code; ``*`` and case are ignored), or both. Nearest first when ``lat`` and ``lon`` are given. Returns at most ``limit`` matches with no next page: refine the query to narrow it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.locations.search({
    evse_id: "NL*ABC*E1001*1",
    lat: 52.37,
    lon: 4.89
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.SearchLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.locations.<a href="/src/api/resources/emsp/resources/locations/client/Client.ts">route</a>({ ...params }) -> Evcloud.LocationList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Locations within ``buffer_km`` of an encoded polyline (Google format, precision 5), in order along the route. Same filters as the map. Returns at most ``limit`` locations with no next page: shorten the route or ``buffer_km`` to narrow it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.locations.route({
    polyline: "_p~iF~ps|U_ulLnnqC_mqNvxq`@",
    buffer_km: 2,
    min_power: 50
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.RouteLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.locations.<a href="/src/api/resources/emsp/resources/locations/client/Client.ts">batch</a>({ ...params }) -> Evcloud.BatchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Up to 500 locations by OCPI key or by ``uid`` (one of the two). Keys or uids that are unknown or out of scope come back in ``missing``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.locations.batch({
    keys: [{
            country_code: "NL",
            party_id: "ABC",
            location_id: "LOC-AMS-001"
        }, {
            country_code: "NL",
            party_id: "ABC",
            location_id: "LOC-GONE"
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.BatchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.locations.<a href="/src/api/resources/emsp/resources/locations/client/Client.ts">getByUid</a>({ ...params }) -> Evcloud.LocationDetail</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One location with its EVSEs, connectors and tariff summary, by its stable ``uid``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.locations.getByUid({
    uid: "3f2b8c1d-6e4a-4b7f-9c2d-8a1e5f0b7c34"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.GetByUidLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.locations.<a href="/src/api/resources/emsp/resources/locations/client/Client.ts">get</a>({ ...params }) -> Evcloud.LocationDetail</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One own or partner location with its EVSEs, connectors and tariff summary, addressed by the CPO's country code and party id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.locations.get({
    location_id: "LOC-AMS-001",
    country_code: "NL",
    party_id: "ABC"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.GetLocationsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LocationsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Emsp Networks
<details><summary><code>client.emsp.networks.<a href="/src/api/resources/emsp/resources/networks/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.NetworkOut, Evcloud.NetworkPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Your base networks and the sub-networks that slice them, filtered by name, CPO, country, type, parent, published state or last update (date_from/date_to).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.emsp.networks.list({
    limit: 50,
    network_type: "TENANT"
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.emsp.networks.list({
    limit: 50,
    network_type: "TENANT"
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.ListNetworksRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `NetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.networks.<a href="/src/api/resources/emsp/resources/networks/client/Client.ts">create</a>({ ...params }) -> Evcloud.NetworkOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A named slice of one of your base networks: some of its CPOs, optionally filtered by country, power, parking and facilities.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.networks.create({
    name: "Fleet fast chargers",
    parent_network_id: 20,
    cpo_ids: ["NL*ABC", "BE*XYZ"],
    description: "DC sites only",
    countries: ["NLD", "BEL"],
    power_types: ["DC"]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.NetworkCreate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `NetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.networks.<a href="/src/api/resources/emsp/resources/networks/client/Client.ts">get</a>({ ...params }) -> Evcloud.NetworkDetailOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

With how many locations and EVSEs it reaches today and how many token groups use it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.networks.get({
    network_id: 21
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.GetNetworksRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `NetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.networks.<a href="/src/api/resources/emsp/resources/networks/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Base networks cannot be deleted. A sub-network assigned to token groups needs ``force=true``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.networks.delete({
    network_id: 21,
    force: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.DeleteNetworksRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `NetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.networks.<a href="/src/api/resources/emsp/resources/networks/client/Client.ts">update</a>({ ...params }) -> Evcloud.NetworkOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Only the fields sent change. A base network's name and filters cannot change; its CPOs and access settings can.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.networks.update({
    network_id: 21,
    cpo_ids: ["NL*ABC"]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.NetworkUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `NetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.networks.<a href="/src/api/resources/emsp/resources/networks/client/Client.ts">listLocations</a>({ ...params }) -> core.Page&lt;Evcloud.NetworkLocationOut, Evcloud.NetworkLocationPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Partner locations of its CPOs, with its filters and active access rules applied, optionally by source, CPO, country or last update (date_from/date_to).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.emsp.networks.listLocations({
    network_id: 21,
    limit: 50,
    country: "NLD"
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.emsp.networks.listLocations({
    network_id: 21,
    limit: 50,
    country: "NLD"
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.ListLocationsNetworksRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `NetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.networks.<a href="/src/api/resources/emsp/resources/networks/client/Client.ts">listRules</a>({ ...params }) -> core.Page&lt;Evcloud.NetworkRuleOut, Evcloud.NetworkRulePage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

With no rules a network shows every location of its CPOs.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.emsp.networks.listRules({
    network_id: 21,
    limit: 50,
    validity: "ACTIVE"
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.emsp.networks.listRules({
    network_id: 21,
    limit: 50,
    validity: "ACTIVE"
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.ListRulesNetworksRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `NetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.networks.<a href="/src/api/resources/emsp/resources/networks/client/Client.ts">createRule</a>({ ...params }) -> Evcloud.NetworkRuleOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

INCLUDE shows only the listed locations, EXCLUDE hides them, optionally within an ``effective_from``/``effective_until`` window.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.networks.createRule({
    network_id: 21,
    rule_type: "EXCLUDE",
    location_ids: ["LOC-AMS-001"]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.NetworkRuleCreate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `NetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.networks.<a href="/src/api/resources/emsp/resources/networks/client/Client.ts">deleteRule</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Removes one access rule; the network's other rules stay in force.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.networks.deleteRule({
    network_id: 21,
    rule_id: 5
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.DeleteRuleNetworksRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `NetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.networks.<a href="/src/api/resources/emsp/resources/networks/client/Client.ts">updateRule</a>({ ...params }) -> Evcloud.NetworkRuleOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Only the fields sent change. ``effective_until`` must be later than ``effective_from``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.networks.updateRule({
    network_id: 21,
    rule_id: 5,
    effective_until: "2027-01-01T00:00:00Z"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.NetworkRuleUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `NetworksClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Emsp Evses
<details><summary><code>client.emsp.evses.<a href="/src/api/resources/emsp/resources/evses/client/Client.ts">status</a>({ ...params }) -> Evcloud.EvseStatusOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Status of one EVSE with its connectors and capabilities, read live. Poll this before a remote start; it is never cached.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.evses.status({
    location_id: "LOC-AMS-001",
    evse_uid: "EVSE-AMS-001-1",
    country_code: "NL",
    party_id: "ABC"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.StatusEvsesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EvsesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Emsp Tariffs
<details><summary><code>client.emsp.tariffs.<a href="/src/api/resources/emsp/resources/tariffs/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.EmspTariffOut, Evcloud.EmspTariffPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Tariffs of the CPOs you reach, in OCPI 2.2.1 shape whatever version the CPO spoke, optionally for one CPO, type, currency or last update (date_from/date_to).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.emsp.tariffs.list({
    limit: 50,
    country_code: "NL",
    party_id: "ABC"
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.emsp.tariffs.list({
    limit: 50,
    country_code: "NL",
    party_id: "ABC"
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.ListTariffsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TariffsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.tariffs.<a href="/src/api/resources/emsp/resources/tariffs/client/Client.ts">get</a>({ ...params }) -> Evcloud.EmspTariffOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One tariff in OCPI 2.2.1 shape, addressed by the CPO's country code and party id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.tariffs.get({
    tariff_id: "TARIFF-DC-FAST",
    country_code: "NL",
    party_id: "ABC"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.GetTariffsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TariffsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.tariffs.<a href="/src/api/resources/emsp/resources/tariffs/client/Client.ts">estimate</a>({ ...params }) -> Evcloud.EstimateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Prices a session on one connector from its tariff: energy, time, flat fee and parking lines, totals with and without VAT, and display strings.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.tariffs.estimate({
    location: {
        country_code: "NL",
        party_id: "ABC",
        location_id: "LOC-AMS-001"
    },
    evse_uid: "EVSE-AMS-001-1",
    connector_id: "1",
    kwh: "30"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.EstimateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TariffsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Emsp Commands
<details><summary><code>client.emsp.commands.<a href="/src/api/resources/emsp/resources/commands/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.CommandOut, Evcloud.CommandPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Commands you sent, newest first, filtered by type, status, route, party, location, EVSE, session, token, creation time or last update (date_from/date_to).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.emsp.commands.list({
    limit: 50,
    authorization_reference: "EZP-AUTH-0001"
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.emsp.commands.list({
    limit: 50,
    authorization_reference: "EZP-AUTH-0001"
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.ListCommandsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CommandsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.commands.<a href="/src/api/resources/emsp/resources/commands/client/Client.ts">get</a>({ ...params }) -> Evcloud.CommandOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One command: its status, the CPO's first answer and the charger's final result. Poll it after sending a command.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.commands.get({
    command_id: "9b2e4c1a-7d3f-4e8b-a1c5-2f6d8e0b4a73"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.GetCommandsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CommandsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.commands.<a href="/src/api/resources/emsp/resources/commands/client/Client.ts">startSession</a>({ ...params }) -> Evcloud.CommandAccepted</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Starts charging for a driver's token at a location, on your own charger or a roaming CPO's. Send country_code and party_id when two parties use the location id. Answers 202 with the command_id; poll emsp_commands_get for the result.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.commands.startSession({
    "Idempotency-Key": "start-DRIVER-1-0930",
    token: {
        uid: "DRIVER-1",
        type: "APP_USER"
    },
    location_id: "LOC-AMS-001",
    evse_uid: "EVSE-AMS-001-1",
    connector_id: "1"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.StartSessionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CommandsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.commands.<a href="/src/api/resources/emsp/resources/commands/client/Client.ts">stopSession</a>({ ...params }) -> Evcloud.CommandAccepted</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stops a running session of one of your drivers. Answers 202 with the command_id; poll emsp_commands_get for the result.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.commands.stopSession({
    session_id: "SESS-1"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.StopSessionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CommandsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.commands.<a href="/src/api/resources/emsp/resources/commands/client/Client.ts">reserveNow</a>({ ...params }) -> Evcloud.CommandAccepted</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Holds an EVSE (or any EVSE of the location) for a driver's token until expiry_date. Answers 202 with the command_id; poll emsp_commands_get for the result.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.commands.reserveNow({
    token: {
        uid: "DRIVER-1",
        type: "APP_USER"
    },
    expiry_date: "2026-09-30T10:15:00Z",
    reservation_id: "RES-1",
    location_id: "LOC-AMS-001",
    evse_uid: "EVSE-AMS-001-1"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.ReserveNowRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CommandsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.commands.<a href="/src/api/resources/emsp/resources/commands/client/Client.ts">cancelReservation</a>({ ...params }) -> Evcloud.CommandAccepted</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Releases a reservation you made with reserve_now. Answers 202 with the command_id; poll emsp_commands_get for the result.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.commands.cancelReservation({
    reservation_id: "RES-1"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.CancelReservationRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CommandsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.commands.<a href="/src/api/resources/emsp/resources/commands/client/Client.ts">unlockConnector</a>({ ...params }) -> Evcloud.CommandAccepted</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Releases a stuck cable from a connector. Answers 202 with the command_id; poll emsp_commands_get for the result.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.commands.unlockConnector({
    location_id: "LOC-AMS-001",
    evse_uid: "EVSE-AMS-001-1",
    connector_id: "1"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.UnlockConnectorRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CommandsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.commands.<a href="/src/api/resources/emsp/resources/commands/client/Client.ts">getChargingProfile</a>({ ...params }) -> Evcloud.CommandAccepted</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Asks the charger for the schedule it applies to the session over the next duration seconds; the schedule arrives in the command's result. Answers 202 with the command_id; poll emsp_commands_get for the result.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.commands.getChargingProfile({
    session_id: "SESS-1",
    duration: 3600
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.GetChargingProfileCommandsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CommandsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.commands.<a href="/src/api/resources/emsp/resources/commands/client/Client.ts">setChargingProfile</a>({ ...params }) -> Evcloud.CommandAccepted</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Limits the power or current of a running session over time. Answers 202 with the command_id; poll emsp_commands_get for the result.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.commands.setChargingProfile({
    session_id: "SESS-1",
    charging_profile: {
        charging_rate_unit: "W",
        charging_profile_period: [{
                start_period: 0,
                limit: 11000
            }]
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.SetChargingProfileRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CommandsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.commands.<a href="/src/api/resources/emsp/resources/commands/client/Client.ts">clearChargingProfile</a>({ ...params }) -> Evcloud.CommandAccepted</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Removes the charging profile you set, so the session charges freely again. Answers 202 with the command_id; poll emsp_commands_get for the result.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.commands.clearChargingProfile({
    session_id: "SESS-1"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.ClearChargingProfileCommandsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CommandsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Emsp Sessions
<details><summary><code>client.emsp.sessions.<a href="/src/api/resources/emsp/resources/sessions/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.EmspSessionOut, Evcloud.EmspSessionPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sessions of your drivers on your own chargers and at partner CPOs, filtered by party, location, EVSE, connector, authorization, token, status, start time or last update (date_from/date_to).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.emsp.sessions.list({
    limit: 50,
    authorization_reference: "EZP-AUTH-0001"
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.emsp.sessions.list({
    limit: 50,
    authorization_reference: "EZP-AUTH-0001"
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.ListSessionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SessionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.sessions.<a href="/src/api/resources/emsp/resources/sessions/client/Client.ts">get</a>({ ...params }) -> Evcloud.EmspSessionOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One session: energy, cost, status. Send country_code and party_id when two parties used the id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.sessions.get({
    session_id: "SESS-1"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.GetSessionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SessionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Emsp Cdrs
<details><summary><code>client.emsp.cdrs.<a href="/src/api/resources/emsp/resources/cdrs/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.EmspCdrOut, Evcloud.EmspCdrPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Charge detail records of your drivers, filtered by party, location, invoice reference, authorization, session, token, start time or last update (date_from/date_to).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.emsp.cdrs.list({
    limit: 50,
    session_id: "SESS-1"
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.emsp.cdrs.list({
    limit: 50,
    session_id: "SESS-1"
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.ListCdrsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CdrsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.cdrs.<a href="/src/api/resources/emsp/resources/cdrs/client/Client.ts">get</a>({ ...params }) -> Evcloud.EmspCdrOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One CDR with its tariffs and totals. Send country_code and party_id when two parties used the id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.cdrs.get({
    cdr_id: "CDR-1"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.GetCdrsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CdrsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Emsp Tokens
<details><summary><code>client.emsp.tokens.<a href="/src/api/resources/emsp/resources/tokens/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.TokenOut, Evcloud.TokenPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Admin or SDK token. The tokens you issued; send ``source=ocpi`` for the ones roaming partners shared, or both sources for all. ``token_id`` is the id the write routes take (null for a partner's token).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.emsp.tokens.list({
    status: "ACTIVE",
    limit: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.emsp.tokens.list({
    status: "ACTIVE",
    limit: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.ListTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.tokens.<a href="/src/api/resources/emsp/resources/tokens/client/Client.ts">provision</a>({ ...params }) -> Evcloud.EmspTokenOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Admin or SDK token. Creates the token as PROVISIONED (not usable); with ``auto_activate`` it is ACTIVE at once. Roaming partners get the change after the response; ``last_push_error`` on the token says when that failed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.tokens.provision({
    uid: "ABC123",
    type: "RFID",
    contract_id: "NLSPIC00000001",
    issuer: "Spirii",
    country_code: "NL",
    party_id: "SPI",
    visual_number: "NL-SPI-000123"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.EmspTokenCreate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.tokens.<a href="/src/api/resources/emsp/resources/tokens/client/Client.ts">resync</a>({ ...params }) -> Evcloud.EmspTokenResyncOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Admin or SDK token. Pushes again, with its current state, every token roaming partners are owed: each one in roaming, and each that left roaming without the partners being told. Use it to recover a push lost while the OCPI gateway was down. A repeat is harmless: a partner is only sent what it lacks. Answers 202; the pushes run after the response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.tokens.resync({
    objects: ["tokens"]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.EmspTokenResync | null` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.tokens.<a href="/src/api/resources/emsp/resources/tokens/client/Client.ts">bulkProvision</a>({ ...params }) -> Evcloud.EmspTokenBulkOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Admin or SDK token. The batch is validated and created as a whole. With ``auto_activate`` each token is then activated in turn; one that cannot be is listed in ``failures`` and stays PROVISIONED.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.tokens.bulkProvision({
    tokens: [{
            uid: "ABC123",
            type: "RFID",
            contract_id: "NLSPIC00000001",
            issuer: "Spirii",
            country_code: "NL",
            party_id: "SPI"
        }]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.EmspTokenBulkCreate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.tokens.<a href="/src/api/resources/emsp/resources/tokens/client/Client.ts">getByUid</a>({ ...params }) -> Evcloud.TokenOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Admin or SDK token. One token, yours or a partner's. When several tokens use the uid the call answers 409: send ``type``, ``country_code`` or ``party_id`` too.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.tokens.getByUid({
    uid: "ABC123"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.GetByUidTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.tokens.<a href="/src/api/resources/emsp/resources/tokens/client/Client.ts">update</a>({ ...params }) -> Evcloud.EmspTokenOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Admin or SDK token. Only the fields sent change. A revoked or expired token cannot change (409). Roaming partners get the change after the response; ``last_push_error`` on the token says when that failed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.tokens.update({
    token_id: 1,
    visual_number: "NL-SPI-000124"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.EmspTokenUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.tokens.<a href="/src/api/resources/emsp/resources/tokens/client/Client.ts">activate</a>({ ...params }) -> Evcloud.EmspTokenOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Admin or SDK token. PROVISIONED → ACTIVE. Roaming partners get the change after the response; ``last_push_error`` on the token says when that failed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.tokens.activate({
    token_id: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.ActivateTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.tokens.<a href="/src/api/resources/emsp/resources/tokens/client/Client.ts">history</a>({ ...params }) -> core.Page&lt;Evcloud.EmspTokenEventOut, Evcloud.EmspTokenEventPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Admin or SDK token. Lifecycle changes of the token, newest first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.emsp.tokens.history({
    token_id: 1,
    limit: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.emsp.tokens.history({
    token_id: 1,
    limit: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.HistoryTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.tokens.<a href="/src/api/resources/emsp/resources/tokens/client/Client.ts">reactivate</a>({ ...params }) -> Evcloud.EmspTokenOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Admin or SDK token. SUSPENDED → ACTIVE. Roaming partners get the change after the response; ``last_push_error`` on the token says when that failed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.tokens.reactivate({
    token_id: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.ReactivateTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.tokens.<a href="/src/api/resources/emsp/resources/tokens/client/Client.ts">revoke</a>({ ...params }) -> Evcloud.EmspTokenOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Admin or SDK token. Final: any status except REVOKED. Roaming partners get the change after the response; ``last_push_error`` on the token says when that failed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.tokens.revoke({
    token_id: 1,
    body: {
        reason: "Card lost"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.RevokeTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.tokens.<a href="/src/api/resources/emsp/resources/tokens/client/Client.ts">suspend</a>({ ...params }) -> Evcloud.EmspTokenOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Admin or SDK token. ACTIVE → SUSPENDED; chargers then refuse it. Roaming partners get the change after the response; ``last_push_error`` on the token says when that failed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.tokens.suspend({
    token_id: 1,
    body: {
        reason: "Unpaid invoice"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.SuspendTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Emsp AuthProviders
<details><summary><code>client.emsp.authProviders.<a href="/src/api/resources/emsp/resources/authProviders/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.EmspAuthProviderOut, Evcloud.EmspAuthProviderPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Endpoints asked for a live verdict on the eMSP tokens linked to them. ``linking_enabled`` says whether tokens may be linked to one.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.emsp.authProviders.list({
    limit: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.emsp.authProviders.list({
    limit: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.ListAuthProvidersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthProvidersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.authProviders.<a href="/src/api/resources/emsp/resources/authProviders/client/Client.ts">create</a>({ ...params }) -> Evcloud.EmspAuthProviderOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. ``provider_slug`` is unique in the workspace, CPO providers included. ``auth_header`` is stored encrypted and never returned.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.authProviders.create({
    provider_slug: "emsp-app",
    name: "Driver app",
    kind: "app",
    realtime_url: "https://app.example/authorize",
    auth_header: {
        name: "Authorization",
        value: "Bearer SECRET"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.EmspAuthProviderCreate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthProvidersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.authProviders.<a href="/src/api/resources/emsp/resources/authProviders/client/Client.ts">get</a>({ ...params }) -> Evcloud.EmspAuthProviderOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. One provider by ``id``, soft-deleted included.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.authProviders.get({
    provider_id: 7
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.GetAuthProvidersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthProvidersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.authProviders.<a href="/src/api/resources/emsp/resources/authProviders/client/Client.ts">update</a>({ ...params }) -> Evcloud.EmspAuthProviderOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Only the fields sent change; ``auth_header: null`` removes the secret header. ``deleted_at`` soft-deletes the provider: its tokens are unlinked and refused until linked to another one.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.authProviders.update({
    provider_id: 7,
    enabled: false
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.EmspAuthProviderUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthProvidersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.authProviders.<a href="/src/api/resources/emsp/resources/authProviders/client/Client.ts">listTokens</a>({ ...params }) -> core.Page&lt;Evcloud.EmspTokenOut, Evcloud.EmspAuthProviderTokenPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. The live tokens linked to the provider, lowest id first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.emsp.authProviders.listTokens({
    provider_id: 7,
    limit: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.emsp.authProviders.listTokens({
    provider_id: 7,
    limit: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.ListTokensAuthProvidersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthProvidersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Emsp Ocpi230
<details><summary><code>client.emsp.ocpi230.<a href="/src/api/resources/emsp/resources/ocpi230/client/Client.ts">listLocations</a>({ ...params }) -> Evcloud.OcpiEnvelopeListOcpiLocation230</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Every location of your workspace in OCPI 2.3.0 shape, whatever version it came in. EVSE statuses are live.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.ocpi230.listLocations({
    offset: 0,
    limit: 50
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.ListLocationsOcpi230Request` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `Ocpi230Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.ocpi230.<a href="/src/api/resources/emsp/resources/ocpi230/client/Client.ts">getLocation</a>({ ...params }) -> Evcloud.OcpiEnvelopeOcpiLocation230</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One location in OCPI 2.3.0 shape, by its owner party and id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.ocpi230.getLocation({
    country_code: "NL",
    party_id: "CPO",
    location_id: "LOC-1"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.GetLocationOcpi230Request` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `Ocpi230Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.ocpi230.<a href="/src/api/resources/emsp/resources/ocpi230/client/Client.ts">getEvse</a>({ ...params }) -> Evcloud.OcpiEnvelopeOcpiEvse230</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One EVSE of a location, with its live status.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.ocpi230.getEvse({
    country_code: "NL",
    party_id: "CPO",
    location_id: "LOC-1",
    evse_uid: "LOC-1-E1"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.GetEvseOcpi230Request` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `Ocpi230Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.ocpi230.<a href="/src/api/resources/emsp/resources/ocpi230/client/Client.ts">getConnector</a>({ ...params }) -> Evcloud.OcpiEnvelopeOcpiConnector230</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One connector of an EVSE.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.ocpi230.getConnector({
    country_code: "NL",
    party_id: "CPO",
    location_id: "LOC-1",
    evse_uid: "LOC-1-E1",
    connector_id: "1"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.GetConnectorOcpi230Request` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `Ocpi230Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.ocpi230.<a href="/src/api/resources/emsp/resources/ocpi230/client/Client.ts">listSessions</a>({ ...params }) -> Evcloud.OcpiEnvelopeListOcpiSession230</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Every session of your workspace in OCPI 2.3.0 shape, whatever version it came in. ``date_from`` is required.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.ocpi230.listSessions({
    date_from: "2026-12-01T00:00:00Z",
    offset: 0,
    limit: 50
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.ListSessionsOcpi230Request` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `Ocpi230Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.ocpi230.<a href="/src/api/resources/emsp/resources/ocpi230/client/Client.ts">getSession</a>({ ...params }) -> Evcloud.OcpiEnvelopeOcpiSession230</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One session in OCPI 2.3.0 shape, by its owner party and id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.ocpi230.getSession({
    country_code: "NL",
    party_id: "CPO",
    session_id: "SESS-1"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.GetSessionOcpi230Request` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `Ocpi230Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.ocpi230.<a href="/src/api/resources/emsp/resources/ocpi230/client/Client.ts">listCdrs</a>({ ...params }) -> Evcloud.OcpiEnvelopeListOcpiCdr230</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Every CDR of your workspace in OCPI 2.3.0 shape, whatever version it came in.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.ocpi230.listCdrs({
    offset: 0,
    limit: 50
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.ListCdrsOcpi230Request` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `Ocpi230Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.ocpi230.<a href="/src/api/resources/emsp/resources/ocpi230/client/Client.ts">getCdr</a>({ ...params }) -> Evcloud.OcpiEnvelopeOcpiCdr230</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One CDR in OCPI 2.3.0 shape, by its owner party and id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.ocpi230.getCdr({
    country_code: "NL",
    party_id: "CPO",
    cdr_id: "CDR-1"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.GetCdrOcpi230Request` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `Ocpi230Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.ocpi230.<a href="/src/api/resources/emsp/resources/ocpi230/client/Client.ts">listTokens</a>({ ...params }) -> Evcloud.OcpiEnvelopeListOcpiToken230</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Admin or SDK token. Every token of your workspace in OCPI 2.3.0 shape, whatever version it came in.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.ocpi230.listTokens({
    offset: 0,
    limit: 50
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.ListTokensOcpi230Request` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `Ocpi230Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.ocpi230.<a href="/src/api/resources/emsp/resources/ocpi230/client/Client.ts">getToken</a>({ ...params }) -> Evcloud.OcpiEnvelopeOcpiToken230</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Admin or SDK token. One token in OCPI 2.3.0 shape, by its owner party and id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.ocpi230.getToken({
    country_code: "NL",
    party_id: "MSP",
    token_uid: "012345678"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.GetTokenOcpi230Request` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `Ocpi230Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.ocpi230.<a href="/src/api/resources/emsp/resources/ocpi230/client/Client.ts">listTariffs</a>({ ...params }) -> Evcloud.OcpiEnvelopeListOcpiTariff230</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Every tariff of your workspace in OCPI 2.3.0 shape, whatever version it came in.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.ocpi230.listTariffs({
    offset: 0,
    limit: 50
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.ListTariffsOcpi230Request` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `Ocpi230Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.emsp.ocpi230.<a href="/src/api/resources/emsp/resources/ocpi230/client/Client.ts">getTariff</a>({ ...params }) -> Evcloud.OcpiEnvelopeOcpiTariff230</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One tariff in OCPI 2.3.0 shape, by its owner party and id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.emsp.ocpi230.getTariff({
    country_code: "NL",
    party_id: "CPO",
    tariff_id: "TARIFF-1"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.emsp.GetTariffOcpi230Request` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `Ocpi230Client.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ocpi Invites
<details><summary><code>client.ocpi.invites.<a href="/src/api/resources/ocpi/resources/invites/client/Client.ts">create</a>({ ...params }) -> Evcloud.PartnerInviteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns Token A and the handshake URLs to hand to the partner, once.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.invites.create({
    country_code: "DE",
    party_id: "EMS",
    role: "EMSP",
    version: "2.2.1",
    expires_days: 30
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PartnerInviteCreateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `InvitesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.invites.<a href="/src/api/resources/ocpi/resources/invites/client/Client.ts">rotate</a>({ ...params }) -> Evcloud.PartnerInviteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Issues a new Token A for a pending invite and invalidates the old one; send the new token to the partner.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.invites.rotate({
    invite_id: 12,
    expires_days: 14
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PartnerInviteUpdateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `InvitesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.invites.<a href="/src/api/resources/ocpi/resources/invites/client/Client.ts">revoke</a>({ ...params }) -> Evcloud.PartnerInviteRevokeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Revokes a pending invite so its Token A can no longer start a credentials handshake.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.invites.revoke({
    invite_id: 12
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.RevokeInvitesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `InvitesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ocpi Partners
<details><summary><code>client.ocpi.partners.<a href="/src/api/resources/ocpi/resources/partners/client/Client.ts">list</a>({ ...params }) -> Evcloud.PartnerResponse[]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists this workspace's roaming partners, one row per partner role (operation). Each row's ``roaming_partner_id`` is the id the sync operations take.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.partners.list({
    role: "EMSP"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.ListPartnersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PartnersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.partners.<a href="/src/api/resources/ocpi/resources/partners/client/Client.ts">register</a>({ ...params }) -> Evcloud.PartnerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Registers a roaming partner role (country_code, party_id, role, OCPI version) for this workspace and links it to a ``roaming_partner_id``. Run the credentials handshake next with ``ocpi_start_credentials_handshake``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.partners.register({
    country_code: "DE",
    party_id: "EMS",
    role: "EMSP",
    ocpi_version: "2.2.1",
    partner_name: "Example eMSP GmbH"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PartnerRegisterRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PartnersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.partners.<a href="/src/api/resources/ocpi/resources/partners/client/Client.ts">get</a>({ ...params }) -> Evcloud.PartnerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns one roaming partner operation by its id. 404 if it does not belong to this workspace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.partners.get({
    partner_id: 7
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.GetPartnersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PartnersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.partners.<a href="/src/api/resources/ocpi/resources/partners/client/Client.ts">remove</a>({ ...params }) -> Evcloud.PartnerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Soft-deletes the partner; its OCPI traffic stops. Needs an SDK token or an admin login.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.partners.remove({
    partner_id: 7
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.RemovePartnersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PartnersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.partners.<a href="/src/api/resources/ocpi/resources/partners/client/Client.ts">update</a>({ ...params }) -> Evcloud.PartnerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a roaming partner's role, version, name or active flag. Only the fields sent change; send ``expected_revision`` to refuse the update if the row changed since you read it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.partners.update({
    partner_id: 7,
    partner_name: "Example eMSP AG"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PartnerUpdateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PartnersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ocpi RoamingPartners
<details><summary><code>client.ocpi.roamingPartners.<a href="/src/api/resources/ocpi/resources/roamingPartners/client/Client.ts">create</a>({ ...params }) -> Evcloud.RoamingPartnerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Adds the party (``country_code`` + ``party_id``) to your workspace's roaming-partner catalog. A party whose catalog partner was removed is restored instead (same ``id``). 409 while the party already has a live catalog partner. File partner operations under it with ``roaming_partner_id`` in ``POST /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.roamingPartners.create({
    name: "Example eMSP GmbH",
    country_code: "DE",
    party_id: "EMS",
    roles: ["EMSP"],
    ocpi_versions: ["2.2.1"],
    website_url: "https://emsp.example.com"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.RoamingPartnerCreateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RoamingPartnersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.roamingPartners.<a href="/src/api/resources/ocpi/resources/roamingPartners/client/Client.ts">get</a>({ ...params }) -> Evcloud.RoamingPartnerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One live catalog partner of your workspace; 404 when unknown or removed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.roamingPartners.get({
    roaming_partner_id: 3
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.GetRoamingPartnersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RoamingPartnersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.roamingPartners.<a href="/src/api/resources/ocpi/resources/roamingPartners/client/Client.ts">remove</a>({ ...params }) -> Evcloud.RoamingPartnerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Soft-deletes the catalog partner and returns it with ``deleted_at`` set; ``POST /ocpi/roaming-partners`` of its party restores it. 409 while partner operations are still filed under it: remove them first with ``DELETE /ocpi/partners/{partner_id}``. Needs an SDK token or an admin login.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.roamingPartners.remove({
    roaming_partner_id: 3
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.RemoveRoamingPartnersRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RoamingPartnersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.roamingPartners.<a href="/src/api/resources/ocpi/resources/roamingPartners/client/Client.ts">update</a>({ ...params }) -> Evcloud.RoamingPartnerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Changes only the fields you send: ``name``, ``website_url`` (``null`` clears it), ``country_code`` / ``party_id``. 409 when the new party belongs to another live catalog partner, or while a partner operation is still filed under the old party.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.roamingPartners.update({
    roaming_partner_id: 3,
    name: "Example eMSP AG"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.RoamingPartnerUpdateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RoamingPartnersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.roamingPartners.<a href="/src/api/resources/ocpi/resources/roamingPartners/client/Client.ts">purge</a>({ ...params }) -> Evcloud.RoamingPurgeOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes the target of your workspace with every row keyed to it, in one transaction; this cannot be undone. A ``partner`` (or a ``credentials`` row filed under one of its operations) takes all its operations; the last live ``operation`` of a partner takes the partner. 404 when the target is not in your workspace. 409 ``roaming_purge_connected`` while a target holds a live handshake (its operation ids follow the code): disconnect first, or send ``force`` for an ``operation`` after the partner was told. 409 ``roaming_purge_referenced`` while a row still references it; nothing is deleted. Needs an SDK token or an admin login.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.roamingPartners.purge({
    kind: "partner",
    id: 3
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.RoamingPurgeRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RoamingPartnersClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ocpi Credentials
<details><summary><code>client.ocpi.credentials.<a href="/src/api/resources/ocpi/resources/credentials/client/Client.ts">status</a>({ ...params }) -> Evcloud.CredentialsHandshakeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the stored handshake with a partner for the path version and role: its endpoints, token state and last exchange.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.credentials.status({
    version: "221",
    role: "cpo",
    partner_id: 7
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.StatusCredentialsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CredentialsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.credentials.<a href="/src/api/resources/ocpi/resources/credentials/client/Client.ts">startHandshake</a>({ ...params }) -> Evcloud.CredentialsHandshakeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Runs the OCPI credentials handshake with a partner of the caller's workspace for the path version and role: fetches its versions with Token A, then exchanges Token B for Token C.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.credentials.startHandshake({
    version: "221",
    role: "cpo",
    body: {
        partner_id: 7,
        partner_url: "https://emsp.example.com/ocpi/versions",
        partner_token: "partner-token-a"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.StartHandshakeCredentialsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CredentialsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.credentials.<a href="/src/api/resources/ocpi/resources/credentials/client/Client.ts">rotate</a>({ ...params }) -> Evcloud.CredentialsHandshakeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Re-runs the credentials exchange with an already registered partner so both sides get fresh tokens.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.credentials.rotate({
    version: "221",
    role: "cpo",
    body: {
        partner_id: 7
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.RotateCredentialsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CredentialsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.credentials.<a href="/src/api/resources/ocpi/resources/credentials/client/Client.ts">unregister</a>({ ...params }) -> Evcloud.CredentialsHandshakeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes the credentials with a partner for the path version and role; it can no longer call us and we stop calling it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.credentials.unregister({
    version: "221",
    role: "cpo",
    body: {
        partner_id: 7
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.UnregisterCredentialsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CredentialsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.credentials.<a href="/src/api/resources/ocpi/resources/credentials/client/Client.ts">pullVersions</a>({ ...params }) -> Evcloud.PartnerVersionsPullResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Calls the partner's versions and version-details endpoints and stores the modules it offers, without changing credentials.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.credentials.pullVersions({
    version: "221",
    role: "cpo",
    partner_url: "https://emsp.example.com/ocpi/versions",
    partner_token: "partner-token-a"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PartnerVersionsPullRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CredentialsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.credentials.<a href="/src/api/resources/ocpi/resources/credentials/client/Client.ts">storeDirect</a>({ ...params }) -> Evcloud.DirectCredentialsOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

For a handshake the caller ran itself, for a role the gateway has no mount for (NSP, NAP, SCSP, OTHER, HUB below 2.3.0). Stores the partner's Token C and our Token B with their versions URLs. ``our_token`` must be a live Token B issued for ``partner_operation_id``. The answer carries row ids only; both tokens are removed from any error the gateway answers.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.credentials.storeDirect({
    version: "221",
    partner_operation_id: 7,
    partner_name: "Example NSP B.V.",
    partner_role: "NSP",
    partner_country_code: "DE",
    partner_party_id: "NSP",
    partner_token: "partner-token-c",
    partner_versions_url: "https://partner.example.com/ocpi/versions",
    our_token: "b_issued_for_partner",
    our_versions_url: "https://ocpi.ev-cloud.io/ocpi/versions"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.DirectCredentialsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CredentialsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.credentials.<a href="/src/api/resources/ocpi/resources/credentials/client/Client.ts">editStored</a>({ ...params }) -> Evcloud.StoredCredentialsOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Edits a partner's stored credentials row of your workspace in place: the token (left out keeps it), the versions URL, the partner name, the active flag and the partner's party (``country_code`` + ``party_id``). No partner is called. 404 when the row is unknown or another workspace's. The answer never carries the token, and a new token is removed from any error the gateway answers.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.credentials.editStored({
    version: "221",
    credentials_id: 41,
    token: "c_REPLACE_WITH_NEW_TOKEN",
    url: "https://partner.example.com/ocpi/versions",
    partner_name: "Example eMSP GmbH",
    country_code: "DE",
    party_id: "EMS",
    is_active: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.StoredCredentialsEditRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CredentialsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ocpi CredentialTokens
<details><summary><code>client.ocpi.credentialTokens.<a href="/src/api/resources/ocpi/resources/credentialTokens/client/Client.ts">issue</a>({ ...params }) -> Evcloud.CredentialTokenIssueResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Mints Token A, B or C for a partner. The token is returned once.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.credentialTokens.issue({
    type: "A",
    partner_id: 7,
    role: "CPO",
    version: "2.2.1"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.CredentialTokenIssueRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CredentialTokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.credentialTokens.<a href="/src/api/resources/ocpi/resources/credentialTokens/client/Client.ts">revoke</a>({ ...params }) -> Evcloud.CredentialTokenRevokeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deactivates a partner's unused Token A or B. Answers ``tokens_revoked: 0`` when nothing was live; 409 for a Token B once the partner holds a Token C.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.credentialTokens.revoke({
    type: "B",
    partner_id: 7
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.CredentialTokenRevokeRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CredentialTokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.credentialTokens.<a href="/src/api/resources/ocpi/resources/credentialTokens/client/Client.ts">lookup</a>({ ...params }) -> Evcloud.TokenLookupOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Resolves a stored token by its value and answers its metadata. The token is a secret: it travels in the body, never in the URL, and is removed from any error the gateway answers. A token of another workspace is 404.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.credentialTokens.lookup({
    token: "c_REPLACE_WITH_ISSUED_TOKEN",
    token_type: "C"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.CredentialTokenLookupRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CredentialTokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ocpi Connections
<details><summary><code>client.ocpi.connections.<a href="/src/api/resources/ocpi/resources/connections/client/Client.ts">check</a>({ ...params }) -> Evcloud.ConnectionCheckResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Calls the partner with the stored credentials token (GET only) and reports each call. Changes nothing on either side.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.connections.check({
    version: "221",
    role: "cpo",
    partner_id: 7
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.ConnectionCheckRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConnectionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ocpi CommandResults
<details><summary><code>client.ocpi.commandResults.<a href="/src/api/resources/ocpi/resources/commandResults/client/Client.ts">deliver</a>({ ...params }) -> Evcloud.CommandResultDeliveryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

For a command a partner eMSP sent to you: POSTs the CommandResult to the eMSP's ``response_url`` (re-delivery, or a result the charger never sent). Read ``outcome``: ``sent`` (acknowledged), ``queued`` (not yet; the gateway keeps re-sending), ``failed`` / ``skipped`` (deadline or attempts spent). First result wins: a delivered command is never re-sent, and a queued one re-sends its first result. 404 when the command is not in your workspace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.commandResults.deliver({
    tracking_id: 42,
    result: "ACCEPTED"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.CommandResultDeliverRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CommandResultsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ocpi CpoData
<details><summary><code>client.ocpi.cpoData.<a href="/src/api/resources/ocpi/resources/cpoData/client/Client.ts">upsertLocation</a>({ ...params }) -> Evcloud.LocationWriteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stores a full OCPI Location for the path version, replacing any existing one with the same id. The owner country_code and party_id are set to this workspace's own identity. Pass ``push_to_partner_id`` to also push it to that partner right away.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.cpoData.upsertLocation({
    version: "221",
    push_to_partner_id: 7,
    body: {
        "id": "LOC-AMS-1",
        "publish": true,
        "name": "Amsterdam depot",
        "address": "Stationsplein 1",
        "city": "Amsterdam",
        "postal_code": "1012 AB",
        "country": "NLD",
        "coordinates": {
            "latitude": "52.379189",
            "longitude": "4.899431"
        },
        "time_zone": "Europe/Amsterdam",
        "evses": [
            {
                "uid": "EVSE-AMS-1-1",
                "evse_id": "NL*OCP*E0001*1",
                "status": "AVAILABLE",
                "connectors": [
                    {
                        "id": "1",
                        "standard": "IEC_62196_T2",
                        "format": "SOCKET",
                        "power_type": "AC_3_PHASE",
                        "max_voltage": 230,
                        "max_amperage": 32,
                        "last_updated": "2026-09-30T10:00:00Z"
                    }
                ],
                "last_updated": "2026-09-30T10:00:00Z"
            }
        ],
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.UpsertLocationCpoDataRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CpoDataClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.cpoData.<a href="/src/api/resources/ocpi/resources/cpoData/client/Client.ts">updateLocation</a>({ ...params }) -> Evcloud.LocationWriteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Applies a partial OCPI Location (PATCH semantics) to a stored location; include ``last_updated``. Pass ``push_to_partner_id`` to also push it to that partner right away.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.cpoData.updateLocation({
    version: "221",
    location_id: "LOC-AMS-1",
    body: {
        "name": "Amsterdam Centraal depot",
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.UpdateLocationCpoDataRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CpoDataClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.cpoData.<a href="/src/api/resources/ocpi/resources/cpoData/client/Client.ts">updateEvseStatus</a>({ ...params }) -> Evcloud.EvseStatusWriteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A charger StatusNotification in roaming is this patch. ``broadcast=true`` sends it to every active eMSP and hub.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.cpoData.updateEvseStatus({
    version: "221",
    location_id: "LOC-AMS-1",
    evse_uid: "EVSE-AMS-1-1",
    body: {
        "status": "CHARGING",
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.UpdateEvseStatusCpoDataRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CpoDataClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.cpoData.<a href="/src/api/resources/ocpi/resources/cpoData/client/Client.ts">updateConnector</a>({ ...params }) -> Evcloud.ConnectorWriteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Applies a partial OCPI Connector to a connector of a stored location's EVSE; include ``last_updated``. Pass ``push_to_partner_id`` to also push it to that partner right away.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.cpoData.updateConnector({
    version: "221",
    location_id: "LOC-AMS-1",
    evse_uid: "EVSE-AMS-1-1",
    connector_id: "1",
    body: {
        "tariff_ids": [
            "TARIFF-AC-STD"
        ],
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.UpdateConnectorCpoDataRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CpoDataClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.cpoData.<a href="/src/api/resources/ocpi/resources/cpoData/client/Client.ts">upsertSession</a>({ ...params }) -> Evcloud.SessionWriteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stores a full OCPI Session for the path version, replacing any existing one with the same id. Pass ``push_to_partner_id`` to also push it to that partner right away.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.cpoData.upsertSession({
    version: "221",
    body: {
        "id": "SES-20260930-0001",
        "start_date_time": "2026-09-30T10:00:00Z",
        "kwh": 11.5,
        "cdr_token": {
            "country_code": "DE",
            "party_id": "EMS",
            "uid": "04A2B3C4D5E6F7",
            "type": "RFID",
            "contract_id": "DE-EMS-C12345678-X"
        },
        "auth_method": "WHITELIST",
        "location_id": "LOC-AMS-1",
        "evse_uid": "EVSE-AMS-1-1",
        "connector_id": "1",
        "currency": "EUR",
        "status": "ACTIVE",
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.UpsertSessionCpoDataRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CpoDataClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.cpoData.<a href="/src/api/resources/ocpi/resources/cpoData/client/Client.ts">updateSession</a>({ ...params }) -> Evcloud.SessionWriteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Applies a partial OCPI Session (for example new kwh or status) to a stored session; include ``last_updated``. Pass ``push_to_partner_id`` to also push it to that partner right away.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.cpoData.updateSession({
    version: "221",
    session_id: "SES-20260930-0001",
    body: {
        "kwh": 18.2,
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.UpdateSessionCpoDataRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CpoDataClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.cpoData.<a href="/src/api/resources/ocpi/resources/cpoData/client/Client.ts">createCdr</a>({ ...params }) -> Evcloud.CdrWriteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stores a CDR (charge detail record), the billed record of a finished session. CDRs cannot be changed once created. Pass ``push_to_partner_id`` to also push it to that partner right away.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.cpoData.createCdr({
    version: "221",
    body: {
        "id": "CDR-20260930-0001",
        "start_date_time": "2026-09-30T08:00:00Z",
        "end_date_time": "2026-09-30T10:00:00Z",
        "session_id": "SES-20260930-0001",
        "cdr_token": {
            "country_code": "DE",
            "party_id": "EMS",
            "uid": "04A2B3C4D5E6F7",
            "type": "RFID",
            "contract_id": "DE-EMS-C12345678-X"
        },
        "auth_method": "WHITELIST",
        "cdr_location": {
            "id": "LOC-AMS-1",
            "address": "Stationsplein 1",
            "city": "Amsterdam",
            "country": "NLD",
            "coordinates": {
                "latitude": "52.379189",
                "longitude": "4.899431"
            },
            "evse_uid": "EVSE-AMS-1-1",
            "evse_id": "NL*OCP*E0001*1",
            "connector_id": "1",
            "connector_standard": "IEC_62196_T2",
            "connector_format": "SOCKET",
            "connector_power_type": "AC_3_PHASE"
        },
        "currency": "EUR",
        "charging_periods": [
            {
                "start_date_time": "2026-09-30T08:00:00Z",
                "dimensions": [
                    {
                        "type": "ENERGY",
                        "volume": 22
                    }
                ]
            }
        ],
        "total_cost": {
            "before_taxes": 7.7,
            "taxes": [
                {
                    "name": "VAT",
                    "amount": 1.62
                }
            ]
        },
        "total_energy": 22,
        "total_time": 2,
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.CreateCdrCpoDataRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CpoDataClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.cpoData.<a href="/src/api/resources/ocpi/resources/cpoData/client/Client.ts">upsertTariff</a>({ ...params }) -> Evcloud.TariffWriteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stores a full OCPI Tariff for the path version, replacing any existing one with the same id. Pass ``push_to_partner_id`` to also push it to that partner right away.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.cpoData.upsertTariff({
    version: "221",
    body: {
        "id": "TARIFF-AC-STD",
        "currency": "EUR",
        "type": "REGULAR",
        "tax_included": "NO",
        "elements": [
            {
                "price_components": [
                    {
                        "type": "ENERGY",
                        "price": 0.35,
                        "vat": 21,
                        "step_size": 1
                    }
                ]
            }
        ],
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.UpsertTariffCpoDataRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CpoDataClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.cpoData.<a href="/src/api/resources/ocpi/resources/cpoData/client/Client.ts">deleteTariff</a>({ ...params }) -> Evcloud.TariffDeleteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Soft-deletes a stored tariff. Pass ``push_to_partner_id`` to also send the DELETE to that partner eMSP.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.cpoData.deleteTariff({
    version: "221",
    tariff_id: "TARIFF-AC-STD"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.DeleteTariffCpoDataRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CpoDataClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.cpoData.<a href="/src/api/resources/ocpi/resources/cpoData/client/Client.ts">cancelReservation</a>({ ...params }) -> Evcloud.ReservationCancelResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancels a reservation made on one of our chargers and sends the eMSP the cancellation. OCPI 2.2.1 and 2.3.0 only.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.cpoData.cancelReservation({
    version: "221",
    ocpp_reservation_id: 1042
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.CancelReservationCpoDataRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CpoDataClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.cpoData.<a href="/src/api/resources/ocpi/resources/cpoData/client/Client.ts">sendActiveChargingProfile</a>({ ...params }) -> Evcloud.ChargingProfileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends the eMSP the charging profile currently active on one of its sessions (the CPO's ActiveChargingProfile callback). OCPI 2.2.1 and 2.3.0 only.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.cpoData.sendActiveChargingProfile({
    version: "221",
    session_id: "SES-20260930-0001",
    partner_id: 7,
    start_date_time: "2026-09-30T10:00:00Z",
    charging_profile: {
        charging_rate_unit: "A",
        charging_profile_period: [{
                start_period: 0,
                limit: 16
            }, {
                start_period: 3600,
                limit: 32
            }]
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.ActiveChargingProfileRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CpoDataClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ocpi Emsp
<details><summary><code>client.ocpi.emsp.<a href="/src/api/resources/ocpi/resources/emsp/client/Client.ts">upsertToken</a>({ ...params }) -> Evcloud.TokenWriteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stores a full OCPI Token on our eMSP side, replacing any existing one with the same uid. Pass ``push_to_partner_id`` to also push it to that partner right away.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.emsp.upsertToken({
    version: "221",
    body: {
        "country_code": "DE",
        "party_id": "EMS",
        "uid": "04A2B3C4D5E6F7",
        "type": "RFID",
        "contract_id": "DE-EMS-C12345678-X",
        "issuer": "Example eMSP GmbH",
        "valid": true,
        "whitelist": "ALLOWED",
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.UpsertTokenEmspRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EmspClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.emsp.<a href="/src/api/resources/ocpi/resources/emsp/client/Client.ts">deleteToken</a>({ ...params }) -> Evcloud.CpmsEmspTokenDeleteOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

OCPI has no token delete, so this withdraws the token: every OCPI version the gateway holds it in is stored with ``valid=false`` and removed from lists. Nothing is sent to partners; to tell a CPO first, update the token with ``valid=false`` and ``push_to_partner_id``. Creating the token again brings it back. Pass ``type`` when several tokens share the uid.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.emsp.deleteToken({
    version: "221",
    token_uid: "04A2B3C4D5E6F7",
    type: "RFID"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.DeleteTokenEmspRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EmspClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.emsp.<a href="/src/api/resources/ocpi/resources/emsp/client/Client.ts">updateToken</a>({ ...params }) -> Evcloud.TokenWriteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Applies a partial OCPI Token to a stored token, for example ``valid=false`` to block it; include ``last_updated``. Pass ``push_to_partner_id`` to also push it to that partner right away.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.emsp.updateToken({
    version: "221",
    token_uid: "04A2B3C4D5E6F7",
    type: "RFID",
    body: {
        "valid": false,
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.UpdateTokenEmspRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EmspClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.emsp.<a href="/src/api/resources/ocpi/resources/emsp/client/Client.ts">sendCommand</a>({ ...params }) -> Evcloud.CommandSendResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the CPO's immediate CommandResponse. The async CommandResult is delivered to the OCPI gateway's own callback; clients cannot set ``response_url``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.emsp.sendCommand({
    version: "221",
    command: "START_SESSION",
    partner_id: 7,
    body: {
        token: {
            "country_code": "DE",
            "party_id": "EMS",
            "uid": "04A2B3C4D5E6F7",
            "type": "RFID",
            "contract_id": "DE-EMS-C12345678-X",
            "issuer": "Example eMSP GmbH",
            "valid": true,
            "whitelist": "ALLOWED",
            "last_updated": "2026-09-30T10:00:00Z"
        },
        location_id: "LOC-AMS-1",
        evse_uid: "EVSE-AMS-1-1"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.SendCommandEmspRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EmspClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.emsp.<a href="/src/api/resources/ocpi/resources/emsp/client/Client.ts">setChargingPreferences</a>({ ...params }) -> Evcloud.ChargingPreferencesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends the CPO charging preferences (profile type, departure time, energy need) for a session it runs. OCPI 2.2.1 and 2.3.0 only.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.emsp.setChargingPreferences({
    version: "221",
    session_id: "SES-20260930-0001",
    partner_id: 7,
    profile_type: "CHEAP",
    departure_time: "2026-10-01T07:00:00Z",
    energy_need: 30
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.ChargingPreferencesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EmspClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.emsp.<a href="/src/api/resources/ocpi/resources/emsp/client/Client.ts">getActiveChargingProfile</a>({ ...params }) -> Evcloud.ChargingProfileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Asks the CPO for the charging profile active on a session it runs. The result arrives asynchronously. OCPI 2.2.1 and 2.3.0 only.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.emsp.getActiveChargingProfile({
    version: "221",
    session_id: "SES-20260930-0001",
    partner_id: 7,
    duration: 3600
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.GetActiveChargingProfileEmspRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EmspClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.emsp.<a href="/src/api/resources/ocpi/resources/emsp/client/Client.ts">setChargingProfile</a>({ ...params }) -> Evcloud.ChargingProfileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Asks the CPO to apply a charging profile to a session it runs. The CPO answers asynchronously. OCPI 2.2.1 and 2.3.0 only.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.emsp.setChargingProfile({
    version: "221",
    session_id: "SES-20260930-0001",
    partner_id: 7,
    charging_profile: {
        charging_rate_unit: "A",
        charging_profile_period: [{
                start_period: 0,
                limit: 16
            }, {
                start_period: 3600,
                limit: 32
            }]
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.ChargingProfileSetRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EmspClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.emsp.<a href="/src/api/resources/ocpi/resources/emsp/client/Client.ts">clearChargingProfile</a>({ ...params }) -> Evcloud.ChargingProfileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Asks the CPO to remove the charging profile set on a session it runs. OCPI 2.2.1 and 2.3.0 only.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.emsp.clearChargingProfile({
    version: "221",
    session_id: "SES-20260930-0001",
    partner_id: 7
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.ClearChargingProfileEmspRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EmspClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.emsp.<a href="/src/api/resources/ocpi/resources/emsp/client/Client.ts">getChargingProfileResult</a>({ ...params }) -> Evcloud.EmspChargingProfileResultOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reads the partner CPO's ChargingProfileResult for a SET, GET_ACTIVE or CLEAR sent with a callback suffix. ``result``, ``profile`` and ``received_at`` are null while the CPO has not answered yet. 404 when no request of this workspace has that suffix.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.emsp.getChargingProfileResult({
    callback_suffix: "b1f6d7b0-4a52-4d7a-9a3e-2d3f1c9e8a11"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.GetChargingProfileResultEmspRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `EmspClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ocpi SyncJobs
<details><summary><code>client.ocpi.syncJobs.<a href="/src/api/resources/ocpi/resources/syncJobs/client/Client.ts">create</a>({ ...params }) -> Evcloud.SyncJobOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Names, and optionally schedules, the sync of one partner, module, direction and OCPI version. Creating the scope of a deleted job brings it back as a new job: its last outcome and cursor are reset, so its next pull starts over. Pulls and pushes record the job's outcome themselves.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.syncJobs.create({
    partner_operation_id: 7,
    module: "locations",
    direction: "PULL",
    name: "Nightly locations",
    schedule_cron: "0 3 * * *",
    schedule_enabled: true,
    next_scheduled_at: "2026-10-01T03:00:00Z"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.SyncJobCreateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncJobsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.syncJobs.<a href="/src/api/resources/ocpi/resources/syncJobs/client/Client.ts">delete</a>({ ...params }) -> Evcloud.SyncJobOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Answers 200 with the deleted job. Its run history stays.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.syncJobs.delete({
    job_id: 42
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.DeleteSyncJobsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncJobsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.syncJobs.<a href="/src/api/resources/ocpi/resources/syncJobs/client/Client.ts">update</a>({ ...params }) -> Evcloud.SyncJobOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Changes only the fields sent; null clears a field. Turning the schedule off clears ``next_scheduled_at``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.syncJobs.update({
    job_id: 42,
    schedule_enabled: false
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.SyncJobUpdateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncJobsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.syncJobs.<a href="/src/api/resources/ocpi/resources/syncJobs/client/Client.ts">pushLocations</a>({ ...params }) -> Evcloud.SyncJobResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Starts one recorded push of all your locations to the partner of a locations PUSH job; one it already holds is not sent. Answers 202 with the run: poll GET /ocpi/sync/pull-jobs/{job_id} for its status and counts.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.syncJobs.pushLocations({
    job_id: 42
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PushLocationsSyncJobsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncJobsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.syncJobs.<a href="/src/api/resources/ocpi/resources/syncJobs/client/Client.ts">startRun</a>({ ...params }) -> Evcloud.SyncRunOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Records a QUEUED run you walk yourself, page by page: pass its ``job_id`` to the pull, then report with PATCH /ocpi/sync/runs/{run_id}. 409 while another run of the same partner, module and version is going: ``run_id`` names it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.syncJobs.startRun({
    job_id: 42,
    triggered_by: "API"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.SyncJobRunRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncJobsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.syncJobs.<a href="/src/api/resources/ocpi/resources/syncJobs/client/Client.ts">park</a>({ ...params }) -> Evcloud.SyncJobOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

For your own scheduler, before it runs a due job: moves ``next_scheduled_at`` to the cron's next time (UTC). 409 when the schedule is off or the job is not due, because another tick claimed it: do not run it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.syncJobs.park({
    job_id: 42
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.ParkSyncJobsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncJobsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.syncJobs.<a href="/src/api/resources/ocpi/resources/syncJobs/client/Client.ts">reportRun</a>({ ...params }) -> Evcloud.SyncRunOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

``paused`` keeps the run RUNNING; any other outcome ends it and is recorded on its job. Sending the same final outcome again changes nothing. 409 when the run ended otherwise or was not started with the runs route.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.syncJobs.reportRun({
    run_id: 812,
    outcome: "ok",
    record_count: 1200
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.SyncRunReportRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncJobsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ocpi Sync
<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">pushLocation</a>({ ...params }) -> Evcloud.SyncPushResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends a stored location to a partner eMSP (PUT to its Locations module). ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.pushLocation({
    version: "221",
    location_id: "LOC-AMS-1",
    partner_id: 7
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PushLocationSyncRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">pushCdr</a>({ ...params }) -> Evcloud.SyncPushResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends a stored CDR to a partner eMSP (POST to its CDRs module). ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.pushCdr({
    version: "221",
    cdr_id: "CDR-20260930-0001",
    partner_id: 7
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PushCdrSyncRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">pushTariff</a>({ ...params }) -> Evcloud.SyncPushResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends a stored tariff to a partner eMSP (PUT to its Tariffs module). ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.pushTariff({
    version: "221",
    tariff_id: "TARIFF-AC-STD",
    partner_id: 7
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PushTariffSyncRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">pushSession</a>({ ...params }) -> Evcloud.SyncPushResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends a stored session to a partner eMSP: the full object, or only ``patch_body`` as a PATCH. ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.pushSession({
    version: "221",
    session_id: "SES-20260930-0001",
    partner_id: 7,
    body: {
        patch_body: {
            "kwh": 18.2,
            "last_updated": "2026-09-30T10:00:00Z"
        }
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PushSessionSyncRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">pushToken</a>({ ...params }) -> Evcloud.SyncPushResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends a stored token to a partner CPO: the full object, or only ``patch_body`` as a PATCH. ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.pushToken({
    version: "221",
    token_uid: "04A2B3C4D5E6F7",
    partner_id: 7,
    type: "RFID",
    body: {
        patch_body: {
            "valid": false,
            "last_updated": "2026-09-30T10:00:00Z"
        }
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PushTokenSyncRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">pushAllTokens</a>({ ...params }) -> Evcloud.SyncPushAllAnswer</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends all of the workspace's tokens to a partner CPO, one PUT per token. ``failures`` lists only the tokens that were not delivered. ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.pushAllTokens({
    version: "221",
    partner_id: 7
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PushAllTokensSyncRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">pullTokens</a>({ ...params }) -> Evcloud.SyncPullAnswer</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches tokens from a partner eMSP's Tokens module, page by page. Results are stored in the OCPI store. Pulls are incremental from the last sync; set ``full_replace=true`` for a full resync (``date_from`` is then ignored). ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.pullTokens({
    version: "221",
    partner_id: 7,
    date_from: "2026-09-29T00:00:00Z",
    limit: 500
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PullTokensSyncRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">pullLocations</a>({ ...params }) -> Evcloud.SyncPullAnswer</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches locations from a partner CPO's Locations module, page by page. Results are stored in the OCPI store. Pulls are incremental from the last sync; set ``full_replace=true`` for a full resync (``date_from`` is then ignored). ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.pullLocations({
    version: "221",
    partner_id: 7,
    date_from: "2026-09-29T00:00:00Z",
    limit: 500
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PullLocationsSyncRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">pullSessions</a>({ ...params }) -> Evcloud.SyncPullAnswer</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches sessions from a partner CPO's Sessions module, page by page. Results are stored in the OCPI store. Pulls are incremental from the last sync; set ``full_replace=true`` for a full resync (``date_from`` is then ignored). ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.pullSessions({
    version: "221",
    partner_id: 7,
    date_from: "2026-09-29T00:00:00Z",
    limit: 500
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PullSessionsSyncRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">pullCdrs</a>({ ...params }) -> Evcloud.SyncPullAnswer</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches CDRs from a partner CPO's CDRs module, page by page. Results are stored in the OCPI store. Pulls are incremental from the last sync; set ``full_replace=true`` for a full resync. ``date_from`` is then ignored. ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.pullCdrs({
    version: "221",
    partner_id: 7,
    date_from: "2026-09-29T00:00:00Z",
    limit: 500
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PullCdrsSyncRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">pullTariffs</a>({ ...params }) -> Evcloud.SyncPullAnswer</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches tariffs from a partner CPO's Tariffs module, page by page. Results are stored in the OCPI store. Pulls are incremental from the last sync; set ``full_replace=true`` for a full resync (``date_from`` is then ignored). ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.pullTariffs({
    version: "221",
    partner_id: 7,
    date_from: "2026-09-29T00:00:00Z",
    limit: 500
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PullTariffsSyncRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">pullHubClientInfoAsEmsp</a>({ ...params }) -> Evcloud.SyncPullAnswer</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches a Hub's ClientInfo list (which parties are reachable through it) into our eMSP side. OCPI 2.2.1 and 2.3.0 only. Results are stored in the OCPI store. Pulls are incremental from the last sync; set ``full_replace=true`` for a full resync (``date_from`` is then ignored). ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.pullHubClientInfoAsEmsp({
    version: "221",
    partner_id: 7
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PullHubClientInfoAsEmspSyncRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">pullHubClientInfoAsCpo</a>({ ...params }) -> Evcloud.SyncPullAnswer</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches a Hub's ClientInfo list (which parties are reachable through it) into our CPO side. OCPI 2.2.1 and 2.3.0 only. Results are stored in the OCPI store. Pulls are incremental from the last sync; set ``full_replace=true`` for a full resync (``date_from`` is then ignored). ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.pullHubClientInfoAsCpo({
    version: "221",
    partner_id: 7
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PullHubClientInfoAsCpoSyncRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">pushCommand</a>({ ...params }) -> Evcloud.CommandSendResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends one command (START_SESSION, STOP_SESSION, RESERVE_NOW, ...) to a partner CPO and stores a tracking row, so the CPO's asynchronous CommandResult is matched to this request. Returns the CPO's immediate CommandResponse. The result URL is always the gateway's own; clients cannot set ``response_url``. 404 when ``partner_id`` is not an active CPO of this workspace at this version.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.pushCommand({
    version: "221",
    partner_id: 7,
    command_type: "START_SESSION",
    payload: {
        token: {
            "country_code": "DE",
            "party_id": "EMS",
            "uid": "04A2B3C4D5E6F7",
            "type": "RFID",
            "contract_id": "DE-EMS-C12345678-X",
            "issuer": "Example eMSP GmbH",
            "valid": true,
            "whitelist": "ALLOWED",
            "last_updated": "2026-09-30T10:00:00Z"
        },
        location_id: "LOC-AMS-1",
        evse_uid: "EVSE-AMS-1-1"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.SyncCommandPushRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">pushChargingProfile</a>({ ...params }) -> Evcloud.ChargingProfileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends a ChargingProfiles SET, GET_ACTIVE or CLEAR for a session to a partner CPO and returns its immediate answer. The CPO's asynchronous result goes to the gateway's own URL; clients cannot set it. OCPI 2.2.1 and 2.3.0 only. 404 when ``partner_id`` is not an eligible CPO.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.pushChargingProfile({
    version: "221",
    partner_id: 7,
    operation: "GET_ACTIVE",
    session_id: "SES-20260930-0001",
    duration: 3600
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.SyncChargingProfilePushRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">pushHubClientInfo</a>({ ...params }) -> Evcloud.HubClientInfoPushResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends the current ClientInfo of one party registered on our Hub to every other connected party. Each recipient gets its own result; an ineligible one is ``SKIPPED``. 404 when the party is not registered on the Hub at this version.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.pushHubClientInfo({
    version: "221",
    country_code: "NL",
    party_id: "TNM",
    role: "EMSP"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.HubClientInfoPushRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">checkLocation</a>({ ...params }) -> Evcloud.SyncCheckResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches one of our locations (or an EVSE / connector of it) from a partner eMSP. Reads only: the partner's answer is returned and nothing is stored. ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.checkLocation({
    version: "221",
    partner_id: 7,
    location_id: "LOC-AMS-1"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.CheckLocationRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">checkSession</a>({ ...params }) -> Evcloud.SyncCheckResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches one of our sessions from a partner eMSP. Reads only: the partner's answer is returned and nothing is stored. ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.checkSession({
    version: "221",
    partner_id: 7,
    session_id: "SES-20260930-0001"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.CheckSessionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">checkCdr</a>({ ...params }) -> Evcloud.SyncCheckResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches one of our CDRs from a partner eMSP. Reads only: the partner's answer is returned and nothing is stored. ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.checkCdr({
    version: "221",
    partner_id: 7,
    cdr_id: "CDR-1"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.CheckCdrRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">checkTokenAsCpo</a>({ ...params }) -> Evcloud.SyncCheckResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches one token by uid from a partner eMSP's Tokens sender. Reads only: the partner's answer is returned and nothing is stored. ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.checkTokenAsCpo({
    version: "221",
    body: {
        partner_id: 7,
        token_uid: "04A2B3C4D5E6F7",
        type: "RFID"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.CheckTokenAsCpoSyncRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">checkTokenAsEmsp</a>({ ...params }) -> Evcloud.SyncCheckResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches one token by uid from a partner CPO's Tokens receiver. Reads only: the partner's answer is returned and nothing is stored. ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.checkTokenAsEmsp({
    version: "221",
    body: {
        partner_id: 7,
        token_uid: "04A2B3C4D5E6F7",
        type: "RFID"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.CheckTokenAsEmspSyncRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">pullTerminals</a>({ ...params }) -> Evcloud.SyncPullAnswer</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches Terminals from a partner PTP's Payments Sender, page by page. Results are stored in the OCPI store. Pulls are incremental from the last sync; set ``full_replace=true`` for a full resync (``date_from`` is then ignored). ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.pullTerminals({
    version: "230",
    partner_id: 7,
    date_from: "2026-09-29T00:00:00Z",
    limit: 100
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PullTerminalsSyncRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">pullFinancialAdvice</a>({ ...params }) -> Evcloud.SyncPullAnswer</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches FinancialAdviceConfirmations from a partner PTP, page by page. Results are stored in the OCPI store. Pulls are incremental from the last sync; set ``full_replace=true`` for a full resync (``date_from`` is then ignored). ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.pullFinancialAdvice({
    version: "230",
    partner_id: 7,
    date_from: "2026-09-29T00:00:00Z",
    limit: 100
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PullFinancialAdviceSyncRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">pullJobStatus</a>({ ...params }) -> Evcloud.SyncJobResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Poll the job a background pull answered with. 404 for an unknown job or one of another workspace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.pullJobStatus({
    job_id: "pull-3f1c9e8a"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PullJobStatusSyncRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">pushJobFailures</a>({ ...params }) -> core.Page&lt;Evcloud.PushJobFailure, Evcloud.PushJobFailuresResponse&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the objects a durable bulk token push did not deliver, ordered by object id. ``final`` tells a refusal the job did not retry from one still failing after its last retry pass. Pass ``next_after`` back as ``after`` for the next page.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.ocpi.sync.pushJobFailures({
    job_id: "pull-3f1c9e8a",
    limit: 100
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.ocpi.sync.pushJobFailures({
    job_id: "pull-3f1c9e8a",
    limit: 100
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PushJobFailuresSyncRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.sync.<a href="/src/api/resources/ocpi/resources/sync/client/Client.ts">deliveryStatus</a>({ ...params }) -> Evcloud.DeliveryStatusResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

``PENDING`` until a partner's push workflow ends, then its final state. 404 for an unknown delivery or one of another workspace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.sync.deliveryStatus({
    delivery_id: "push:22222222-2222-2222-2222-222222222222:locations:LOC-AMS-1:7:1762848000000"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.DeliveryStatusSyncRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ocpi SyncSchedules
<details><summary><code>client.ocpi.syncSchedules.<a href="/src/api/resources/ocpi/resources/syncSchedules/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.CronScheduleOut, Evcloud.CronScheduleListOut&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Pages the workspace's live schedules, ordered by id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.ocpi.syncSchedules.list({
    module: "tokens"
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.ocpi.syncSchedules.list({
    module: "tokens"
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.ListSyncSchedulesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncSchedulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.syncSchedules.<a href="/src/api/resources/ocpi/resources/syncSchedules/client/Client.ts">create</a>({ ...params }) -> Evcloud.CronScheduleOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stores a cron schedule that pulls or pushes one OCPI module. Without ``partner_operation_id`` it is the workspace-wide default.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.syncSchedules.create({
    module: "tokens",
    action: "PULL_DELTA",
    cron: "*/15 * * * *",
    partner_operation_id: 7,
    name: "Pull tokens every 15 minutes",
    lookback_seconds: 900
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.SyncScheduleCreateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncSchedulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.syncSchedules.<a href="/src/api/resources/ocpi/resources/syncSchedules/client/Client.ts">get</a>({ ...params }) -> Evcloud.CronScheduleOut</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.syncSchedules.get({
    schedule_id: 5
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.GetSyncSchedulesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncSchedulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.syncSchedules.<a href="/src/api/resources/ocpi/resources/syncSchedules/client/Client.ts">delete</a>({ ...params }) -> Evcloud.CronScheduleOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Answers 200 with the deleted schedule.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.syncSchedules.delete({
    schedule_id: 5
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.DeleteSyncSchedulesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncSchedulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.syncSchedules.<a href="/src/api/resources/ocpi/resources/syncSchedules/client/Client.ts">update</a>({ ...params }) -> Evcloud.CronScheduleOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Changes only the fields sent. Send ``expected_revision`` to refuse the change (409) when the schedule changed since you read it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.syncSchedules.update({
    schedule_id: 5,
    enabled: false,
    expected_revision: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.SyncScheduleUpdateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `SyncSchedulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ocpi Payments
<details><summary><code>client.ocpi.payments.<a href="/src/api/resources/ocpi/resources/payments/client/Client.ts">listTerminals</a>({ ...params }) -> Evcloud.CpmsCpoTerminalListOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reads one page of Terminals from the partner PTP (Payments Sender).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.payments.listTerminals({
    version: "230",
    partner_id: 7,
    date_from: "2026-09-29T00:00:00Z",
    limit: 100
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.ListTerminalsPaymentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PaymentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.payments.<a href="/src/api/resources/ocpi/resources/payments/client/Client.ts">upsertTerminal</a>({ ...params }) -> Evcloud.CpmsCpoTerminalWriteOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stores a Terminal for this CPO, replacing any with the same ``terminal_id``. Nothing is sent to a partner: the CPO is the Payments Receiver.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.payments.upsertTerminal({
    version: "230",
    body: {
        "terminal_id": "TERM-001",
        "customer_reference": "OMV",
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.UpsertTerminalPaymentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PaymentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.payments.<a href="/src/api/resources/ocpi/resources/payments/client/Client.ts">activateTerminal</a>({ ...params }) -> Evcloud.CpmsCpoTerminalActivateOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Asks the partner PTP (Payments Sender) to activate a Terminal.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.payments.activateTerminal({
    version: "230",
    partner_id: 7,
    body: {
        "reference": "Term-SerialNumber",
        "location_ids": [
            "LOC-AMS-1"
        ],
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.ActivateTerminalPaymentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PaymentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.payments.<a href="/src/api/resources/ocpi/resources/payments/client/Client.ts">getTerminal</a>({ ...params }) -> Evcloud.CpmsCpoTerminalFetchOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reads one Terminal from the partner PTP (Payments Sender).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.payments.getTerminal({
    version: "230",
    terminal_id: "TERM-001",
    partner_id: 7
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.GetTerminalPaymentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PaymentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.payments.<a href="/src/api/resources/ocpi/resources/payments/client/Client.ts">replaceTerminal</a>({ ...params }) -> Evcloud.CpmsCpoTerminalPutOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends the full Terminal to the partner PTP (PUT). A ``terminal_id`` in the body must match the path.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.payments.replaceTerminal({
    version: "230",
    terminal_id: "TERM-001",
    partner_id: 7,
    body: {
        "customer_reference": "OMV",
        "invoice_base_url": "https://invoices.example.com",
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.ReplaceTerminalPaymentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PaymentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.payments.<a href="/src/api/resources/ocpi/resources/payments/client/Client.ts">assignTerminalLocations</a>({ ...params }) -> Evcloud.CpmsCpoTerminalAssignmentWriteOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends ``location_ids`` and/or ``evse_uids`` to the partner PTP (PATCH).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.payments.assignTerminalLocations({
    version: "230",
    terminal_id: "TERM-001",
    partner_id: 7,
    body: {
        "location_ids": [
            "LOC-AMS-1",
            "LOC-AMS-2"
        ]
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.AssignTerminalLocationsPaymentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PaymentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.payments.<a href="/src/api/resources/ocpi/resources/payments/client/Client.ts">deactivateTerminal</a>({ ...params }) -> Evcloud.CpmsCpoTerminalDeactivateOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Asks the partner PTP (Payments Sender) to deactivate a Terminal.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.payments.deactivateTerminal({
    version: "230",
    terminal_id: "TERM-001",
    partner_id: 7
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.DeactivateTerminalPaymentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PaymentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.payments.<a href="/src/api/resources/ocpi/resources/payments/client/Client.ts">listFinancialAdvice</a>({ ...params }) -> Evcloud.CpmsCpoFinancialAdviceListOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reads one page of FinancialAdviceConfirmations from the partner PTP.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.payments.listFinancialAdvice({
    version: "230",
    partner_id: 7,
    date_from: "2026-09-29T00:00:00Z",
    limit: 100
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.ListFinancialAdvicePaymentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PaymentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.payments.<a href="/src/api/resources/ocpi/resources/payments/client/Client.ts">createFinancialAdvice</a>({ ...params }) -> Evcloud.CpmsCpoFinancialAdviceWriteOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stores a FinancialAdviceConfirmation for this CPO. Its ``authorization_reference`` must match one of the CPO's sessions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.payments.createFinancialAdvice({
    version: "230",
    body: {
        "id": "FAC-001",
        "authorization_reference": "AUTH-001",
        "total_costs": {
            "before_taxes": 10
        },
        "currency": "EUR",
        "eft_data": [
            "MERCHANT-REF-1234"
        ],
        "capture_status_code": "SUCCESS",
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.CreateFinancialAdvicePaymentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PaymentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.payments.<a href="/src/api/resources/ocpi/resources/payments/client/Client.ts">getFinancialAdvice</a>({ ...params }) -> Evcloud.CpmsCpoFinancialAdviceFetchOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reads one FinancialAdviceConfirmation from the partner PTP.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.payments.getFinancialAdvice({
    version: "230",
    financial_advice_confirmation_id: "FAC-001",
    partner_id: 7
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.GetFinancialAdvicePaymentsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PaymentsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ocpi Ptp
<details><summary><code>client.ocpi.ptp.<a href="/src/api/resources/ocpi/resources/ptp/client/Client.ts">upsertTerminal</a>({ ...params }) -> Evcloud.CpmsPtpTerminalWriteOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

As the PTP: stores the Terminal for the CPO ``partner_id`` and POSTs it to that CPO's Payments Receiver.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.ptp.upsertTerminal({
    version: "230",
    partner_id: 7,
    body: {
        "terminal_id": "TERM-001",
        "customer_reference": "OMV",
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.UpsertTerminalPtpRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PtpClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.ptp.<a href="/src/api/resources/ocpi/resources/ptp/client/Client.ts">patchTerminal</a>({ ...params }) -> Evcloud.CpmsPtpTerminalWriteOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

As the PTP: changes some fields of a stored Terminal, then POSTs the full Terminal to the CPO (its Receiver has no PUT).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.ptp.patchTerminal({
    version: "230",
    terminal_id: "TERM-001",
    partner_id: 7,
    body: {
        "city": "Amsterdam",
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PatchTerminalPtpRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PtpClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.ptp.<a href="/src/api/resources/ocpi/resources/ptp/client/Client.ts">createFinancialAdvice</a>({ ...params }) -> Evcloud.CpmsPtpFinancialAdviceWriteOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

As the PTP: stores the FinancialAdviceConfirmation for the CPO ``partner_id`` and POSTs it to that CPO.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.ptp.createFinancialAdvice({
    version: "230",
    partner_id: 7,
    body: {
        "id": "FAC-001",
        "authorization_reference": "AUTH-001",
        "total_costs": {
            "before_taxes": 10
        },
        "currency": "EUR",
        "eft_data": [
            "MERCHANT-REF-1234"
        ],
        "capture_status_code": "SUCCESS",
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.CreateFinancialAdvicePtpRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PtpClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.ptp.<a href="/src/api/resources/ocpi/resources/ptp/client/Client.ts">sendCommand</a>({ ...params }) -> Evcloud.PtpCommandSendResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the CPO's immediate CommandResponse and a ``callback_suffix``. The async CommandResult is delivered to the OCPI gateway's own callback (clients cannot set ``response_url``); read it with the command-result route.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.ptp.sendCommand({
    version: "230",
    command: "START_SESSION",
    partner_id: 7,
    body: {
        token: {
            "country_code": "DE",
            "party_id": "EMS",
            "uid": "04A2B3C4D5E6F7",
            "type": "RFID"
        },
        location_id: "LOC-AMS-1"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.SendCommandPtpRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PtpClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.ptp.<a href="/src/api/resources/ocpi/resources/ptp/client/Client.ts">getCommandResult</a>({ ...params }) -> Evcloud.EmspCommandResultOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

``result``, ``message`` and ``received_at`` are null while the CPO has not answered yet. 404 when no command was sent with that suffix.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.ptp.getCommandResult({
    version: "230",
    callback_suffix: "6f1c2a9e-3b7d-4c55-9a0e-2d8f1b7c4e10"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.GetCommandResultPtpRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PtpClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ocpi Logs
<details><summary><code>client.ocpi.logs.<a href="/src/api/resources/ocpi/resources/logs/client/Client.ts">list</a>({ ...params }) -> Evcloud.OcpiLogResponse[]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The audited OCPI HTTP exchanges with partners, newest first. Every filter is optional; ``role`` keeps the exchanges the workspace took part in as that role. Page with ``offset`` and ``limit``. Headers are not returned.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.logs.list({
    module: "sessions",
    http_status: 400,
    limit: 50
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.ListLogsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LogsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.logs.<a href="/src/api/resources/ocpi/resources/logs/client/Client.ts">get</a>({ ...params }) -> Evcloud.OcpiLogResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One audit row of the workspace; another workspace's row is a 404 too.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.logs.get({
    log_id: "6f1c2f0e-2b6e-4a43-9f6a-0d1b7c9e4a10"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.GetLogsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `LogsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ocpi Workspace
<details><summary><code>client.ocpi.workspace.<a href="/src/api/resources/ocpi/resources/workspace/client/Client.ts">putBusinessDetails</a>({ ...params }) -> Evcloud.BusinessDetailsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sets the OCPI BusinessDetails (name, website, logo) your Credentials advertise to partners, and the roles when sent. ``website`` and ``logo`` left out are cleared. Always the caller's own workspace. ``country_code`` and ``party_id`` (together) set the workspace's OCPI party; 409 when another workspace holds it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.workspace.putBusinessDetails({
    name: "EV Brand",
    website: "https://ev.example",
    roles: ["CPO", "EMSP"]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.BusinessDetailsPutRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `WorkspaceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.workspace.<a href="/src/api/resources/ocpi/resources/workspace/client/Client.ts">patchBusinessDetails</a>({ ...params }) -> Evcloud.BusinessDetailsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Changes only the fields sent; ``website`` and ``logo`` set to null clear them, ``name`` and ``roles`` cannot be null. Always the caller's own workspace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.workspace.patchBusinessDetails({
    name: "EV Brand"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.BusinessDetailsPatchRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `WorkspaceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.workspace.<a href="/src/api/resources/ocpi/resources/workspace/client/Client.ts">provision</a>({ ...params }) -> Evcloud.WorkspaceProvisionOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates the OCPI side of a workspace Studio has just created, with the party (``country_code`` + ``party_id``) its owner chose; without ``party_id`` the gateway derives a free one. Idempotent: an existing workspace keeps its party and only follows the slug. 409 ``party_taken`` when another workspace holds the chosen party, ``org_slug_taken`` when another workspace holds the slug; nothing is created. Only an admin token Studio signed may call it (403 for SDK and OAuth tokens).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.workspace.provision({
    target_workspace_id: "6a1f0c2e-3b4d-4c5e-8f9a-0b1c2d3e4f5a",
    slug: "depot-2",
    name: "Depot 2",
    parent_id: "550e8400-e29b-41d4-a716-446655440000",
    country_code: "NL",
    party_id: "DP2"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.WorkspaceProvisionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `WorkspaceClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ocpi Privacy
<details><summary><code>client.ocpi.privacy.<a href="/src/api/resources/ocpi/resources/privacy/client/Client.ts">eraseToken</a>({ ...params }) -> Evcloud.TokenErasureResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Anonymizes the token uid and contract id in every session, CDR and command of the workspace (OCPI 2.1.1, 2.2.1, 2.3.0), deletes the partner tokens with that uid and the analytics copies naming it. The workspace's own tokens are kept. ``dry_run`` (default true) only counts; send ``dry_run: false`` to erase, which cannot be undone. Repeating it is safe: a repeat counts 0. A 502 can mean the analytics store failed and nothing was committed; call again.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.privacy.eraseToken({
    token_uid: "04A2B3C4D5E6F7",
    dry_run: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.TokenErasureRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `PrivacyClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ocpi RoamingData
<details><summary><code>client.ocpi.roamingData.<a href="/src/api/resources/ocpi/resources/roamingData/client/Client.ts">deleteLocation</a>({ ...params }) -> Evcloud.RoamingLocationDeleteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

``copies=partner`` (default) soft-deletes a partner's copies at every OCPI version; none left is still 200, and the partner's next push or pull brings it back. ``copies=own`` soft-deletes our own copies that no live site is behind, without telling partners; 404 when none matched. Retire a live site through the CPO API instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.roamingData.deleteLocation({
    country_code: "DE",
    party_id: "ABC",
    location_id: "LOC-1",
    copies: "partner"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.DeleteLocationRoamingDataRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RoamingDataClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ocpi Bookings
<details><summary><code>client.ocpi.bookings.<a href="/src/api/resources/ocpi/resources/bookings/client/Client.ts">upsertBookingLocation</a>({ ...params }) -> Evcloud.BookingLocationWriteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stores a full OCPI BookingLocation (what can be booked at a location and on which terms), replacing any existing one with the same id. Pass ``push_to_partner_id`` to also PUT it to that partner eMSP right away.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.bookings.upsertBookingLocation({
    version: "230",
    push_to_partner_id: 3,
    body: {
        "id": "BLOC-AMS-1",
        "location_id": "LOC-AMS-1",
        "booking_option": {
            "evse_uid": "EVSE-AMS-1-1",
            "connector_types": [
                "IEC_62196_T2"
            ]
        },
        "policy": {
            "reservation_required": false
        },
        "tariff_ids": [
            "TARIFF-AC-STD"
        ],
        "booking_terms": {
            "supported_access_methods": [
                "TOKEN"
            ],
            "change_until_minutes": 60,
            "cancel_until_minutes": 120
        },
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.UpsertBookingLocationBookingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BookingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.bookings.<a href="/src/api/resources/ocpi/resources/bookings/client/Client.ts">updateBookingLocation</a>({ ...params }) -> Evcloud.BookingLocationWriteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Applies a partial OCPI BookingLocation (PATCH semantics) to a stored one; include ``last_updated``. Pass ``push_to_partner_id`` to also send it to that partner eMSP right away.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.bookings.updateBookingLocation({
    version: "230",
    booking_location_id: "BLOC-AMS-1",
    body: {
        "booking_terms": {
            "supported_access_methods": [
                "TOKEN"
            ],
            "change_until_minutes": 60,
            "cancel_until_minutes": 30
        },
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.UpdateBookingLocationBookingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BookingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.bookings.<a href="/src/api/resources/ocpi/resources/bookings/client/Client.ts">upsertBooking</a>({ ...params }) -> Evcloud.BookingWriteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stores a full OCPI Booking, replacing any existing one with the same id. Pass ``push_to_partner_id`` to also PUT it to that partner eMSP right away; ``push`` in the answer reports that push.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.bookings.upsertBooking({
    version: "230",
    body: {
        "id": "BOOK-20261001-0001",
        "request_id": "BREQ-20260930-0001",
        "location_id": "LOC-AMS-1",
        "period": {
            "start_date_time": "2026-10-01T08:00:00Z",
            "end_date_time": "2026-10-01T10:00:00Z"
        },
        "reservation_status": "RESERVED",
        "authorization_reference": "AUTH-REF-0001",
        "booking_terms": {
            "supported_access_methods": [
                "TOKEN"
            ],
            "change_until_minutes": 60,
            "cancel_until_minutes": 120
        },
        "booking_requests": [
            {
                "request_status": "ACCEPTED",
                "booking_request": {
                    "country_code": "DE",
                    "party_id": "EMS",
                    "request_id": "BREQ-20260930-0001",
                    "location_id": "LOC-AMS-1",
                    "booking_location_id": "BLOC-AMS-1",
                    "period": {
                        "start_date_time": "2026-10-01T08:00:00Z",
                        "end_date_time": "2026-10-01T10:00:00Z"
                    },
                    "authorization_reference": "AUTH-REF-0001"
                },
                "request_received": "2026-09-30T10:00:00Z"
            }
        ],
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.UpsertBookingBookingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BookingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.bookings.<a href="/src/api/resources/ocpi/resources/bookings/client/Client.ts">updateBooking</a>({ ...params }) -> Evcloud.BookingWriteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Applies a partial OCPI Booking (PATCH semantics) to a stored booking, for example a new ``reservation_status``; include ``last_updated``. Pass ``push_to_partner_id`` to also send the stored booking to that partner eMSP right away.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.bookings.updateBooking({
    version: "230",
    booking_id: "BOOK-20261001-0001",
    body: {
        "reservation_status": "FULFILLED",
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.UpdateBookingBookingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BookingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.bookings.<a href="/src/api/resources/ocpi/resources/bookings/client/Client.ts">createBookingRequest</a>({ ...params }) -> Evcloud.BookingRequestWriteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Validates an OCPI BookingRequest on our eMSP side. Pass ``push_to_partner_id`` to also POST it to that partner CPO right away; the CPO's answer is in ``push``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.bookings.createBookingRequest({
    version: "230",
    push_to_partner_id: 3,
    body: {
        "country_code": "DE",
        "party_id": "EMS",
        "request_id": "BREQ-20260930-0001",
        "location_id": "LOC-AMS-1",
        "booking_location_id": "BLOC-AMS-1",
        "period": {
            "start_date_time": "2026-10-01T08:00:00Z",
            "end_date_time": "2026-10-01T10:00:00Z"
        },
        "authorization_reference": "AUTH-REF-0001"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.CreateBookingRequestBookingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BookingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.bookings.<a href="/src/api/resources/ocpi/resources/bookings/client/Client.ts">pushBooking</a>({ ...params }) -> Evcloud.SyncPushResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends one stored BookingLocation or Booking to a partner eMSP's Bookings module: a full PUT, or a PATCH of ``patch_body`` only. Send an ``Idempotency-Key`` to make a retry safe. ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.bookings.pushBooking({
    version: "230",
    partner_id: 7,
    resource: "booking",
    object_id: "BOOK-20261001-0001"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.BookingPushRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BookingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.bookings.<a href="/src/api/resources/ocpi/resources/bookings/client/Client.ts">pushBookingRequest</a>({ ...params }) -> Evcloud.SyncPushResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

POSTs one BookingRequest to a partner CPO's Bookings module. The CPO's answer (the created booking, or a refusal) is in the response. Send an ``Idempotency-Key`` to make a retry safe. ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.bookings.pushBookingRequest({
    version: "230",
    partner_id: 7,
    request_id: "BREQ-20260930-0001",
    booking_request: {
        "country_code": "DE",
        "party_id": "EMS",
        "request_id": "BREQ-20260930-0001",
        "location_id": "LOC-AMS-1",
        "booking_location_id": "BLOC-AMS-1",
        "period": {
            "start_date_time": "2026-10-01T08:00:00Z",
            "end_date_time": "2026-10-01T10:00:00Z"
        },
        "authorization_reference": "AUTH-REF-0001"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.BookingRequestPushRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BookingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.bookings.<a href="/src/api/resources/ocpi/resources/bookings/client/Client.ts">pullBookings</a>({ ...params }) -> Evcloud.SyncPullAnswer</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches bookings from a partner CPO's Bookings module, page by page. Results are stored in the OCPI store. Pulls are incremental from the last sync; set ``full_replace=true`` for a full resync. ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.bookings.pullBookings({
    version: "230",
    partner_id: 7,
    date_from: "2026-09-29T00:00:00Z",
    limit: 500
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PullBookingsBookingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BookingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.bookings.<a href="/src/api/resources/ocpi/resources/bookings/client/Client.ts">pullBookingLocations</a>({ ...params }) -> Evcloud.SyncPullAnswer</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches booking locations from a partner CPO's Bookings module, page by page. Results are stored in the OCPI store. Pulls are incremental from the last sync; set ``full_replace=true`` for a full resync. ``partner_id`` is the roaming partner id (``roaming_partner_id``), not the operation id from ``GET /ocpi/partners``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.bookings.pullBookingLocations({
    version: "230",
    partner_id: 7,
    date_from: "2026-09-29T00:00:00Z",
    limit: 500
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PullBookingLocationsBookingsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BookingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ocpi Broadcast
<details><summary><code>client.ocpi.broadcast.<a href="/src/api/resources/ocpi/resources/broadcast/client/Client.ts">broadcastLocation</a>({ ...params }) -> Evcloud.LocationBroadcastResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stores the Location tree, then PUTs it to each eligible eMSP at the newest version that partner is connected at. The path version is the version of the body only; it does not choose partners. ``pushes`` has one result per partner; ``retry`` is true when a push failed for a transient reason and the same call should be sent again.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.broadcast.broadcastLocation({
    version: "221",
    body: {
        "id": "LOC-AMS-1",
        "publish": true,
        "name": "Amsterdam depot",
        "address": "Stationsplein 1",
        "city": "Amsterdam",
        "postal_code": "1012 AB",
        "country": "NLD",
        "coordinates": {
            "latitude": "52.379189",
            "longitude": "4.899431"
        },
        "time_zone": "Europe/Amsterdam",
        "evses": [
            {
                "uid": "EVSE-AMS-1-1",
                "evse_id": "NL*OCP*E0001*1",
                "status": "AVAILABLE",
                "connectors": [
                    {
                        "id": "1",
                        "standard": "IEC_62196_T2",
                        "format": "SOCKET",
                        "power_type": "AC_3_PHASE",
                        "max_voltage": 230,
                        "max_amperage": 32,
                        "last_updated": "2026-09-30T10:00:00Z"
                    }
                ],
                "last_updated": "2026-09-30T10:00:00Z"
            }
        ],
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.BroadcastLocationBroadcastRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BroadcastClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.broadcast.<a href="/src/api/resources/ocpi/resources/broadcast/client/Client.ts">broadcastLocationAnyVersion</a>({ ...params }) -> Evcloud.LocationBroadcastResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Same as the versioned route, without a version in the path: the body is the 2.3.0 Location and each partner gets it at its own newest version. ``pushes`` has one result per partner.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.broadcast.broadcastLocationAnyVersion({
    body: {
        "id": "LOC-AMS-1",
        "publish": true,
        "name": "Amsterdam depot",
        "address": "Stationsplein 1",
        "city": "Amsterdam",
        "postal_code": "1012 AB",
        "country": "NLD",
        "coordinates": {
            "latitude": "52.379189",
            "longitude": "4.899431"
        },
        "time_zone": "Europe/Amsterdam",
        "evses": [
            {
                "uid": "EVSE-AMS-1-1",
                "evse_id": "NL*OCP*E0001*1",
                "status": "AVAILABLE",
                "connectors": [
                    {
                        "id": "1",
                        "standard": "IEC_62196_T2",
                        "format": "SOCKET",
                        "power_type": "AC_3_PHASE",
                        "max_voltage": 230,
                        "max_amperage": 32,
                        "last_updated": "2026-09-30T10:00:00Z"
                    }
                ],
                "last_updated": "2026-09-30T10:00:00Z"
            }
        ],
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.BroadcastLocationAnyVersionBroadcastRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BroadcastClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.broadcast.<a href="/src/api/resources/ocpi/resources/broadcast/client/Client.ts">broadcastEvseStatus</a>({ ...params }) -> Evcloud.EvseStatusBroadcastResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stores the EVSE status, then PATCHes it to each eligible eMSP at the newest version that partner is connected at. When the stored status is newer, nothing is pushed and ``skipped`` says why. Body fields ``country_code`` and ``party_id`` select the owner party when the workspace has several.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.broadcast.broadcastEvseStatus({
    version: "221",
    location_id: "LOC-AMS-1",
    evse_uid: "EVSE-AMS-1-1",
    body: {
        "status": "CHARGING",
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.BroadcastEvseStatusBroadcastRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BroadcastClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.broadcast.<a href="/src/api/resources/ocpi/resources/broadcast/client/Client.ts">broadcastEvseStatusAnyVersion</a>({ ...params }) -> Evcloud.EvseStatusBroadcastResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Same as the versioned route, without a version in the path: each partner gets the PATCH at its own newest version.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.broadcast.broadcastEvseStatusAnyVersion({
    location_id: "LOC-AMS-1",
    evse_uid: "EVSE-AMS-1-1",
    body: {
        "status": "CHARGING",
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.BroadcastEvseStatusAnyVersionBroadcastRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BroadcastClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.broadcast.<a href="/src/api/resources/ocpi/resources/broadcast/client/Client.ts">broadcastConnector</a>({ ...params }) -> Evcloud.ConnectorBroadcastResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stores a Connector change, then PATCHes it to each eligible eMSP. The connector must already exist in the stored location: a broadcast never creates one (422). When the stored connector is newer, nothing is pushed and ``skipped`` says why.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.broadcast.broadcastConnector({
    version: "221",
    location_id: "LOC-AMS-1",
    evse_uid: "EVSE-AMS-1-1",
    connector_id: "1",
    body: {
        "tariff_ids": [
            "TARIFF-AC-STD"
        ],
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.BroadcastConnectorBroadcastRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BroadcastClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.broadcast.<a href="/src/api/resources/ocpi/resources/broadcast/client/Client.ts">broadcastConnectorAnyVersion</a>({ ...params }) -> Evcloud.ConnectorBroadcastResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Same as the versioned route, without a version in the path: each partner gets the PATCH at its own newest version.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.broadcast.broadcastConnectorAnyVersion({
    location_id: "LOC-AMS-1",
    evse_uid: "EVSE-AMS-1-1",
    connector_id: "1",
    body: {
        "tariff_ids": [
            "TARIFF-AC-STD"
        ],
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.BroadcastConnectorAnyVersionBroadcastRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BroadcastClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.broadcast.<a href="/src/api/resources/ocpi/resources/broadcast/client/Client.ts">broadcastTariff</a>({ ...params }) -> Evcloud.TariffBroadcastResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stores the Tariff where it is newer than the stored one, then PUTs it to each eMSP at the newest version eligible for Tariffs. A body without ``tax_included`` is read as prices excluding VAT, with a warning.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.broadcast.broadcastTariff({
    body: {
        "id": "TARIFF-AC-STD",
        "currency": "EUR",
        "type": "REGULAR",
        "tax_included": "NO",
        "elements": [
            {
                "price_components": [
                    {
                        "type": "ENERGY",
                        "price": 0.35,
                        "vat": 21,
                        "step_size": 1
                    }
                ]
            }
        ],
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.BroadcastTariffBroadcastRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BroadcastClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.broadcast.<a href="/src/api/resources/ocpi/resources/broadcast/client/Client.ts">removeTariffBroadcast</a>({ ...params }) -> Evcloud.TariffBroadcastResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Soft-deletes the stored Tariff, then DELETEs it on each eMSP that may hold it. A newer stored Tariff makes the removal stale: nothing is removed or sent. With ``partner_id`` the Tariff is only withdrawn from that eMSP and stays stored.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.broadcast.removeTariffBroadcast({
    tariff_id: "tariff_id",
    body: null
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.RemoveTariffBroadcastBroadcastRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BroadcastClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.broadcast.<a href="/src/api/resources/ocpi/resources/broadcast/client/Client.ts">deliverSession</a>({ ...params }) -> Evcloud.SessionDeliverResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stores a Session (2.3.0 shape) and delivers it to the eMSP that owns its token, at that partner's newest version. Kept for callers that still use this path: new code should use ``POST /ocpi/cpo/{version}/sessions``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.broadcast.deliverSession({
    body: {
        "id": "SES-20260930-0001",
        "start_date_time": "2026-09-30T10:00:00Z",
        "kwh": 11.5,
        "cdr_token": {
            "country_code": "DE",
            "party_id": "EMS",
            "uid": "04A2B3C4D5E6F7",
            "type": "RFID",
            "contract_id": "DE-EMS-C12345678-X"
        },
        "auth_method": "WHITELIST",
        "location_id": "LOC-AMS-1",
        "evse_uid": "EVSE-AMS-1-1",
        "connector_id": "1",
        "currency": "EUR",
        "status": "ACTIVE",
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.DeliverSessionBroadcastRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BroadcastClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.broadcast.<a href="/src/api/resources/ocpi/resources/broadcast/client/Client.ts">deliverCdr</a>({ ...params }) -> Evcloud.CdrDeliverResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stores a CDR (2.3.0 shape) and delivers it to the eMSP that owns its token, at that partner's newest version. Kept for callers that still use this path: new code should use ``POST /ocpi/cpo/{version}/cdrs``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.broadcast.deliverCdr({
    body: {
        "id": "CDR-20260930-0001",
        "start_date_time": "2026-09-30T08:00:00Z",
        "end_date_time": "2026-09-30T10:00:00Z",
        "session_id": "SES-20260930-0001",
        "cdr_token": {
            "country_code": "DE",
            "party_id": "EMS",
            "uid": "04A2B3C4D5E6F7",
            "type": "RFID",
            "contract_id": "DE-EMS-C12345678-X"
        },
        "auth_method": "WHITELIST",
        "cdr_location": {
            "id": "LOC-AMS-1",
            "address": "Stationsplein 1",
            "city": "Amsterdam",
            "country": "NLD",
            "coordinates": {
                "latitude": "52.379189",
                "longitude": "4.899431"
            },
            "evse_uid": "EVSE-AMS-1-1",
            "evse_id": "NL*OCP*E0001*1",
            "connector_id": "1",
            "connector_standard": "IEC_62196_T2",
            "connector_format": "SOCKET",
            "connector_power_type": "AC_3_PHASE"
        },
        "currency": "EUR",
        "charging_periods": [
            {
                "start_date_time": "2026-09-30T08:00:00Z",
                "dimensions": [
                    {
                        "type": "ENERGY",
                        "volume": 22
                    }
                ]
            }
        ],
        "total_cost": {
            "before_taxes": 7.7,
            "taxes": [
                {
                    "name": "VAT",
                    "amount": 1.62
                }
            ]
        },
        "total_energy": 22,
        "total_time": 2,
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.DeliverCdrBroadcastRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BroadcastClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.broadcast.<a href="/src/api/resources/ocpi/resources/broadcast/client/Client.ts">pushTokenToAll</a>({ ...params }) -> Evcloud.TokenBroadcastResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stores one Token (2.3.0 shape) where it is newer than the stored one, then PUTs it to each connected partner CPO or Hub at the newest version eligible for Tokens. A partner that already holds this ``last_updated`` is not sent it again. To send every stored token to one partner instead, use ``POST /ocpi/sync/{version}/emsp/tokens/push-all``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.broadcast.pushTokenToAll({
    body: {
        "country_code": "DE",
        "party_id": "EMS",
        "uid": "04A2B3C4D5E6F7",
        "type": "RFID",
        "contract_id": "DE-EMS-C12345678-X",
        "issuer": "Example eMSP GmbH",
        "valid": false,
        "whitelist": "ALLOWED",
        "last_updated": "2026-09-30T10:00:00Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.PushTokenToAllBroadcastRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BroadcastClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ocpi Authorize
<details><summary><code>client.ocpi.authorize.<a href="/src/api/resources/ocpi/resources/authorize/client/Client.ts">authorizeToken</a>({ ...params }) -> Evcloud.TokenAuthorizeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A CPO asks the partner eMSP that owns a driver token (by ``country_code`` and ``party_id``) for an OCPI AuthorizationInfo. The token owner is asked at its own OCPI version: a ``type`` or ``connector_ids`` that version lacks is downgraded and listed in ``warnings``. ``allowed`` is the eMSP's verdict; ``decision_source`` says whether it came from the partner or a local fallback.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.authorize.authorizeToken({
    token_uid: "04A2B3C4D5E6F7",
    country_code: "DE",
    party_id: "EMS",
    type: "RFID"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.TokenAuthorizeRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthorizeClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpi.authorize.<a href="/src/api/resources/ocpi/resources/authorize/client/Client.ts">authorizeTokenForVersion</a>({ ...params }) -> Evcloud.TokenAuthorizeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Alias of ``POST /ocpi/authorize/tokens`` for callers that keep a version in the path. The path version is ignored: the body is the unversioned one and the owner eMSP is asked at its own version.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpi.authorize.authorizeTokenForVersion({
    version: "221",
    body: {
        token_uid: "04A2B3C4D5E6F7",
        country_code: "DE",
        party_id: "EMS"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpi.AuthorizeTokenForVersionAuthorizeRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `AuthorizeClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Ocpp Commands
<details><summary><code>client.ocpp.commands.<a href="/src/api/resources/ocpp/resources/commands/client/Client.ts">send</a>({ ...params }) -> Evcloud.CommandDispatchOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Sends one OCPP CALL (``command`` with payload ``msg``) to ``charger_id``. The payload is validated against the OCPP schema of ``ocpp_version``; the charger must be registered, enabled and connected (409 otherwise). ``results[0].status`` is ``sent``, or ``failed`` when it could not be queued. Follow the outcome with ``ocpp.commands.get`` using ``results[0].ocpp_message_id``. Reuse ``idempotency_key`` to retry safely.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpp.commands.send({
    ocpp_version: "v16",
    authorization_reference: "AUTHREF-1",
    command: "RemoteStartTransaction",
    charger_id: "CP-AMS-001",
    msg: {
        "idTag": "044943121F1A80",
        "connectorId": 1
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpp.OcppCommand` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CommandsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ocpp.commands.<a href="/src/api/resources/ocpp/resources/commands/client/Client.ts">get</a>({ ...params }) -> Evcloud.CommandStatusOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lifecycle of a sent command: ``queued``, ``sent``, then ``completed`` (``response_payload`` holds the charger's answer), ``failed`` (``error_code`` / ``error_description``) or ``timeout``. Pass ``charge_point_id`` when two chargers may have used the same message id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.ocpp.commands.get({
    tracking_id: "a1b2c3d4e5f6"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.ocpp.GetCommandsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CommandsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Proxy Backends
<details><summary><code>client.proxy.backends.<a href="/src/api/resources/proxy/resources/backends/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.BackendOut, Evcloud.BackendPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Your workspace's CSMS backends, by priority. Auth header values are never returned.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.proxy.backends.list();
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.proxy.backends.list();
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.ListBackendsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BackendsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.backends.<a href="/src/api/resources/proxy/resources/backends/client/Client.ts">create</a>({ ...params }) -> Evcloud.BackendOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. ``auth`` takes header values and TLS file paths; they are stored but never returned. TLS needs a ``wss://`` url.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.backends.create({
    name: "primary-csms",
    url: "wss://csms.example.com/ocpp",
    priority: 100,
    auth: {
        "headers": {
            "Authorization": "Bearer <token>"
        }
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.BackendCreate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BackendsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.backends.<a href="/src/api/resources/proxy/resources/backends/client/Client.ts">getByName</a>({ ...params }) -> Evcloud.BackendOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Backend names are unique in your workspace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.backends.getByName({
    name: "primary-csms"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.GetByNameBackendsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BackendsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.backends.<a href="/src/api/resources/proxy/resources/backends/client/Client.ts">get</a>({ ...params }) -> Evcloud.BackendOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One backend of your workspace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.backends.get({
    backend_id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.GetBackendsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BackendsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.backends.<a href="/src/api/resources/proxy/resources/backends/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.backends.delete({
    backend_id: "backend_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.DeleteBackendsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BackendsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.backends.<a href="/src/api/resources/proxy/resources/backends/client/Client.ts">update</a>({ ...params }) -> Evcloud.BackendUpdated</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Send ``expected_revision`` to refuse the write (409) if the row changed since you read it. ``command_permissions`` and ``ocpp_versions`` set the CSMS's command categories and OCPP versions; the answer's ``owned_chargers`` counts the chargers this CSMS owns, which a wrong ``ocpp_versions`` disconnects.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.backends.update({
    backend_id: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    enabled: false,
    expected_revision: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.BackendUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BackendsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Proxy RoutingPolicies
<details><summary><code>client.proxy.routingPolicies.<a href="/src/api/resources/proxy/resources/routingPolicies/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.RoutingPolicyOut, Evcloud.RoutingPolicyPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Uplink (station to CSMS) and downlink (CSMS to station) policies of your chargers.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.proxy.routingPolicies.list();
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.proxy.routingPolicies.list();
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.ListRoutingPoliciesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RoutingPoliciesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.routingPolicies.<a href="/src/api/resources/proxy/resources/routingPolicies/client/Client.ts">create</a>({ ...params }) -> Evcloud.RoutingPolicyOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Uplink policies set ``role`` (``owner`` answers the charger, ``mirror`` only receives); downlink policies set ``allowed``. The backend needs a routing rule for the charger.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.routingPolicies.create({
    charge_point_id: "CP-AMS-001",
    backend_id: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    direction: "uplink",
    role: "owner"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.RoutingPolicyCreate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RoutingPoliciesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.routingPolicies.<a href="/src/api/resources/proxy/resources/routingPolicies/client/Client.ts">get</a>({ ...params }) -> Evcloud.RoutingPolicyOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One routing policy of your workspace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.routingPolicies.get({
    routing_policy_id: "7c9e6679-7425-40de-944b-e07fc1f90ae7"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.GetRoutingPoliciesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RoutingPoliciesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.routingPolicies.<a href="/src/api/resources/proxy/resources/routingPolicies/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.routingPolicies.delete({
    routing_policy_id: "routing_policy_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.DeleteRoutingPoliciesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RoutingPoliciesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.routingPolicies.<a href="/src/api/resources/proxy/resources/routingPolicies/client/Client.ts">update</a>({ ...params }) -> Evcloud.RoutingPolicyOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Send ``expected_revision`` to refuse the write (409) if the row changed since you read it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.routingPolicies.update({
    routing_policy_id: "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    role: "mirror"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.RoutingPolicyUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RoutingPoliciesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Proxy RoutingRules
<details><summary><code>client.proxy.routingRules.<a href="/src/api/resources/proxy/resources/routingRules/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.RoutingRuleOut, Evcloud.RoutingRulePage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Which backends each charger is routed to, lowest ``priority`` first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.proxy.routingRules.list();
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.proxy.routingRules.list();
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.ListRoutingRulesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RoutingRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.routingRules.<a href="/src/api/resources/proxy/resources/routingRules/client/Client.ts">create</a>({ ...params }) -> Evcloud.RoutingRuleOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Routes a charger to a backend; ``downlink_actions`` limits the CALLs that backend may send.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.routingRules.create({
    charge_point_id: "CP-AMS-001",
    backend_id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.RoutingRuleCreate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RoutingRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.routingRules.<a href="/src/api/resources/proxy/resources/routingRules/client/Client.ts">get</a>({ ...params }) -> Evcloud.RoutingRuleOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One routing rule of your workspace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.routingRules.get({
    routing_rule_id: "5b2f8d4e-1a3c-4e6f-8b7d-9c0a1e2f3b4d"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.GetRoutingRulesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RoutingRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.routingRules.<a href="/src/api/resources/proxy/resources/routingRules/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.routingRules.delete({
    routing_rule_id: "routing_rule_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.DeleteRoutingRulesRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RoutingRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.routingRules.<a href="/src/api/resources/proxy/resources/routingRules/client/Client.ts">update</a>({ ...params }) -> Evcloud.RoutingRuleOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Send ``expected_revision`` to refuse the write (409) if the row changed since you read it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.routingRules.update({
    routing_rule_id: "5b2f8d4e-1a3c-4e6f-8b7d-9c0a1e2f3b4d",
    priority: 200
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.RoutingRuleUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RoutingRulesClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Proxy ChargerPoints
<details><summary><code>client.proxy.chargerPoints.<a href="/src/api/resources/proxy/resources/chargerPoints/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.ChargerPointOut, Evcloud.ChargerPointPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Chargers registered with the proxy, with their security profile and last authentication failure.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.proxy.chargerPoints.list();
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.proxy.chargerPoints.list();
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.ListChargerPointsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargerPointsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.chargerPoints.<a href="/src/api/resources/proxy/resources/chargerPoints/client/Client.ts">bulkUpdate</a>({ ...params }) -> Evcloud.ChargerBulkOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Sets ``enabled`` and/or ``group_id`` (``null`` clears it) on up to 1000 chargers listed by ``charge_point_ids``. Ids that are not in your workspace are skipped; 404 when none matched.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargerPoints.bulkUpdate({
    charge_point_ids: ["CP-AMS-001"],
    enabled: false
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.ChargerBulkUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargerPointsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.chargerPoints.<a href="/src/api/resources/proxy/resources/chargerPoints/client/Client.ts">get</a>({ ...params }) -> Evcloud.ChargerPointOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One charger registered with the proxy. Passwords and certificates are never returned, only whether they are set.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargerPoints.get({
    charge_point_id: "CP-AMS-001"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.GetChargerPointsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargerPointsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.chargerPoints.<a href="/src/api/resources/proxy/resources/chargerPoints/client/Client.ts">delete</a>({ ...params }) -> Evcloud.ChargerDeleteOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login (Studio lets any workspace member delete a charger). Deletes the charger, its configuration keys, its routing rules and its id routes in one transaction; the proxy refuses its connection from now on. Session and log history is kept. Send ``Idempotency-Key`` to retry safely.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargerPoints.delete({
    charge_point_id: "CP-AMS-001"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.DeleteChargerPointsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargerPointsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.chargerPoints.<a href="/src/api/resources/proxy/resources/chargerPoints/client/Client.ts">update</a>({ ...params }) -> Evcloud.ChargerPointOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Change its label, hardware details or metadata, or disable it (``enabled: false``: the proxy refuses its connection). Send ``expected_revision`` to refuse the write (409) if it changed since you read it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargerPoints.update({
    charge_point_id: "CP-AMS-001",
    label: "Amsterdam lot, bay 1"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.ChargerPointUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargerPointsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.chargerPoints.<a href="/src/api/resources/proxy/resources/chargerPoints/client/Client.ts">getPncCapability</a>({ ...params }) -> Evcloud.ChargerPncOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Whether an OCPP 1.6 charger supports Plug & Charge, from the configuration keys it last reported; the charger is not asked. An OCPP 2.x charger answers 409.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargerPoints.getPncCapability({
    charge_point_id: "CP-AMS-001"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.GetPncCapabilityChargerPointsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargerPointsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.chargerPoints.<a href="/src/api/resources/proxy/resources/chargerPoints/client/Client.ts">getSeccIdentity</a>({ ...params }) -> Evcloud.SeccIdentityOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The SECC ids and organization the charger may put in its V2G certificate requests. 404 when none is stored.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargerPoints.getSeccIdentity({
    charge_point_id: "CP-AMS-001"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.GetSeccIdentityChargerPointsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargerPointsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.chargerPoints.<a href="/src/api/resources/proxy/resources/chargerPoints/client/Client.ts">putSeccIdentity</a>({ ...params }) -> Evcloud.SeccIdentityOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Replaces any earlier identity. The charger must be registered in the workspace; it need not have connected yet.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargerPoints.putSeccIdentity({
    charge_point_id: "CP-AMS-001",
    secc_ids: ["DE*ABC*E1"],
    organization_name: "ABC Charging"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.SeccIdentityUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargerPointsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.chargerPoints.<a href="/src/api/resources/proxy/resources/chargerPoints/client/Client.ts">deleteSeccIdentity</a>({ ...params }) -> Evcloud.SeccIdentityOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Answers the removed identity. The charger's V2G certificate requests are rejected from now on.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargerPoints.deleteSeccIdentity({
    charge_point_id: "CP-AMS-001"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.DeleteSeccIdentityChargerPointsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargerPointsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Proxy ChargerAdmission
<details><summary><code>client.proxy.chargerAdmission.<a href="/src/api/resources/proxy/resources/chargerAdmission/client/Client.ts">get</a>() -> Evcloud.ChargerAdmissionOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

How unknown chargers get into your workspace: the mode, the IP allowlist and the registration window.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargerAdmission.get();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `ChargerAdmissionClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.chargerAdmission.<a href="/src/api/resources/proxy/resources/chargerAdmission/client/Client.ts">setMode</a>({ ...params }) -> Evcloud.ChargerAdmissionOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. ``auto_register``: an unknown charger registers on first connect, and a registration window that is open is closed. ``registration_window``: it registers only while a window is open.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargerAdmission.setMode({
    mode: "registration_window"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.ChargerAdmissionModeUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargerAdmissionClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.chargerAdmission.<a href="/src/api/resources/proxy/resources/chargerAdmission/client/Client.ts">setIpAllowlist</a>({ ...params }) -> Evcloud.ChargerAdmissionOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Replaces the allowlist of client IP ranges (CIDR) the proxy accepts charger connections from. An empty list allows any address.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargerAdmission.setIpAllowlist({
    allowed_cidrs: ["203.0.113.0/24"]
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.IpAllowlistUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargerAdmissionClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Proxy RegistrationWindow
<details><summary><code>client.proxy.registrationWindow.<a href="/src/api/resources/proxy/resources/registrationWindow/client/Client.ts">open</a>({ ...params }) -> Evcloud.ChargerAdmissionOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Lets unknown chargers register for ``duration_seconds`` and sets the mode to ``registration_window``. On a window that is already open this extends it: ``opened_at`` is kept, it never closes earlier, and it keeps its group unless you send ``group_id``. 422 when ``group_id`` is not a group of your workspace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.registrationWindow.open({
    duration_seconds: 3600,
    group_id: "8d1e2f3a-4b5c-4d6e-9f70-a1b2c3d4e5f6"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.RegistrationWindowOpen` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RegistrationWindowClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.registrationWindow.<a href="/src/api/resources/proxy/resources/registrationWindow/client/Client.ts">close</a>({ ...params }) -> Evcloud.ChargerAdmissionOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Stops letting unknown chargers register, now. Nothing is written when no window is open.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.registrationWindow.close();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.CloseRegistrationWindowRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RegistrationWindowClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.registrationWindow.<a href="/src/api/resources/proxy/resources/registrationWindow/client/Client.ts">setGroup</a>({ ...params }) -> Evcloud.ChargerAdmissionOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Sets the group given to chargers that register in the window; ``group_id: null`` clears it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.registrationWindow.setGroup({
    group_id: "8d1e2f3a-4b5c-4d6e-9f70-a1b2c3d4e5f6"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.RegistrationWindowGroupUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `RegistrationWindowClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Proxy ChargerRegistry
<details><summary><code>client.proxy.chargerRegistry.<a href="/src/api/resources/proxy/resources/chargerRegistry/client/Client.ts">register</a>({ ...params }) -> Evcloud.ChargerPointOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Adds the charger to the registry so the proxy accepts its connection. The path names the charger; ``charge_point_id`` in the body is optional and, when sent, must equal it. Send ``Idempotency-Key`` to retry safely.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargerRegistry.register({
    charge_point_idPathParam: "CP-AMS-001",
    charge_point_id: "CP-AMS-001",
    security_profile: 2
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.ChargerRegistryCreate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargerRegistryClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.chargerRegistry.<a href="/src/api/resources/proxy/resources/chargerRegistry/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The proxy refuses the charger's connection from now on.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargerRegistry.delete({
    charge_point_id: "CP-AMS-001"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.DeleteChargerRegistryRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargerRegistryClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.chargerRegistry.<a href="/src/api/resources/proxy/resources/chargerRegistry/client/Client.ts">update</a>({ ...params }) -> Evcloud.ChargerPointOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Changes only the fields sent. Send ``expected_revision`` to refuse the write (409) if the entry changed since you read it. Needs an SDK token or an admin login; a Studio member may only set the security profile, password and OCPP version of an entry nobody has set up yet.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargerRegistry.update({
    charge_point_id: "CP-AMS-001",
    enabled: false
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.ChargerRegistryUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargerRegistryClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.chargerRegistry.<a href="/src/api/resources/proxy/resources/chargerRegistry/client/Client.ts">armBootPendingOnce</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The charger's next BootNotification is answered ``Pending`` once, so it reconfigures before it is accepted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargerRegistry.armBootPendingOnce({
    charge_point_id: "CP-AMS-001"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.ArmBootPendingOnceChargerRegistryRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargerRegistryClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.chargerRegistry.<a href="/src/api/resources/proxy/resources/chargerRegistry/client/Client.ts">pinClientCertificate</a>({ ...params }) -> Evcloud.ChargerPointOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sets the charger's security profile 3 client certificate (PEM, leaf first).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargerRegistry.pinClientCertificate({
    charge_point_id: "CP-AMS-001",
    certificate_pem: "-----BEGIN CERTIFICATE-----\nMIIBMIIBMIIBMIIBMIIBMIIBMIIBMIIBMIIBMIIBMIIBMIIBMIIBMIIBMIIBMIIBMIIBMIIBMIIBMIIB\n-----END CERTIFICATE-----\n"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.ClientCertificateIn` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargerRegistryClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.chargerRegistry.<a href="/src/api/resources/proxy/resources/chargerRegistry/client/Client.ts">revokeClientCertificate</a>({ ...params }) -> Evcloud.ChargerPointOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Removes the pinned client certificate; the charger can no longer connect with it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargerRegistry.revokeClientCertificate({
    charge_point_id: "CP-AMS-001"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.RevokeClientCertificateChargerRegistryRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargerRegistryClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.chargerRegistry.<a href="/src/api/resources/proxy/resources/chargerRegistry/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.ChargerPointOut, Evcloud.ChargerPointPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The chargers registered with the proxy, by charge point id. Passwords and certificates are never returned, only whether they are set.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.proxy.chargerRegistry.list();
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.proxy.chargerRegistry.list();
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.ListChargerRegistryRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargerRegistryClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.chargerRegistry.<a href="/src/api/resources/proxy/resources/chargerRegistry/client/Client.ts">get</a>({ ...params }) -> Evcloud.ChargerPointOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One registered charger of your workspace; another workspace's charger is a 404.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargerRegistry.get({
    charge_point_id: "CP-AMS-001"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.GetChargerRegistryRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargerRegistryClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Proxy ChargerGroups
<details><summary><code>client.proxy.chargerGroups.<a href="/src/api/resources/proxy/resources/chargerGroups/client/Client.ts">list</a>() -> Evcloud.ChargerGroupList</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Every charger group of your workspace, by name.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargerGroups.list();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `ChargerGroupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.chargerGroups.<a href="/src/api/resources/proxy/resources/chargerGroups/client/Client.ts">create</a>({ ...params }) -> Evcloud.ChargerGroupOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login (Studio lets any workspace member manage groups). Group names are unique in your workspace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargerGroups.create({
    name: "Depot",
    description: "Chargers at the Amsterdam depot"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.ChargerGroupCreate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargerGroupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.chargerGroups.<a href="/src/api/resources/proxy/resources/chargerGroups/client/Client.ts">get</a>({ ...params }) -> Evcloud.ChargerGroupOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One charger group of your workspace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargerGroups.get({
    group_id: "8d1e2f3a-4b5c-4d6e-9f70-a1b2c3d4e5f6"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.GetChargerGroupsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargerGroupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.chargerGroups.<a href="/src/api/resources/proxy/resources/chargerGroups/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login (Studio lets any workspace member manage groups).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargerGroups.delete({
    group_id: "group_id"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.DeleteChargerGroupsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargerGroupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.chargerGroups.<a href="/src/api/resources/proxy/resources/chargerGroups/client/Client.ts">update</a>({ ...params }) -> Evcloud.ChargerGroupOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login (Studio lets any workspace member manage groups). Changes only the fields sent.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargerGroups.update({
    group_id: "8d1e2f3a-4b5c-4d6e-9f70-a1b2c3d4e5f6",
    name: "Depot 2"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.ChargerGroupUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargerGroupsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Proxy ChargeSessions
<details><summary><code>client.proxy.chargeSessions.<a href="/src/api/resources/proxy/resources/chargeSessions/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.ChargerConnectionOut, Evcloud.ChargerConnectionPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

WebSocket connections your chargers opened to the proxy, newest first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.proxy.chargeSessions.list();
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.proxy.chargeSessions.list();
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.ListChargeSessionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargeSessionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.chargeSessions.<a href="/src/api/resources/proxy/resources/chargeSessions/client/Client.ts">get</a>({ ...params }) -> Evcloud.ChargerConnectionOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One charger connection to the proxy.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.chargeSessions.get({
    charge_session_id: "c4a7e2b1-6d3f-4a8e-9b2c-1f0e5d4c3b2a"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.GetChargeSessionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ChargeSessionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Proxy BackendSessions
<details><summary><code>client.proxy.backendSessions.<a href="/src/api/resources/proxy/resources/backendSessions/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.BackendConnectionOut, Evcloud.BackendConnectionPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Connections the proxy opened to your backends on behalf of a charger, newest first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.proxy.backendSessions.list();
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.proxy.backendSessions.list();
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.ListBackendSessionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BackendSessionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.backendSessions.<a href="/src/api/resources/proxy/resources/backendSessions/client/Client.ts">get</a>({ ...params }) -> Evcloud.BackendConnectionOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One connection the proxy opened to a backend.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.backendSessions.get({
    backend_session_id: "e1f2a3b4-c5d6-4e7f-8a9b-0c1d2e3f4a5b"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.GetBackendSessionsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `BackendSessionsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Proxy FrameLogs
<details><summary><code>client.proxy.frameLogs.<a href="/src/api/resources/proxy/resources/frameLogs/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.ChargePointLogOut, Evcloud.ChargePointLogPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Frames the proxy relayed between your chargers and backends, newest first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.proxy.frameLogs.list();
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.proxy.frameLogs.list();
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.ListFrameLogsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FrameLogsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.frameLogs.<a href="/src/api/resources/proxy/resources/frameLogs/client/Client.ts">get</a>({ ...params }) -> Evcloud.ChargePointLogOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One frame, with its full payload.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.frameLogs.get({
    frame_log_id: "9a8b7c6d-5e4f-4a3b-8c2d-1e0f9a8b7c6d"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.GetFrameLogsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `FrameLogsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Proxy Configuration
<details><summary><code>client.proxy.configuration.<a href="/src/api/resources/proxy/resources/configuration/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.ConfigurationOut, Evcloud.ConfigurationPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

OCPP configuration keys the proxy stores for your chargers.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.proxy.configuration.list();
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.proxy.configuration.list();
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.ListConfigurationRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConfigurationClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.configuration.<a href="/src/api/resources/proxy/resources/configuration/client/Client.ts">update</a>({ ...params }) -> Evcloud.ConfigurationOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Sets the value the proxy stores for one charger's key; ``value: null`` clears it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.configuration.update({
    charge_point_id: "CP-AMS-001",
    key: "HeartbeatInterval",
    value: "300"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.ConfigurationUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `ConfigurationClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Proxy TranslationSettings
<details><summary><code>client.proxy.translationSettings.<a href="/src/api/resources/proxy/resources/translationSettings/client/Client.ts">get</a>() -> Evcloud.TranslationSettingsOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

How the proxy translates between a charger and a CSMS without a common OCPP version. Off, with the default values, until it is set.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.translationSettings.get();

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requestOptions:** `TranslationSettingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.translationSettings.<a href="/src/api/resources/proxy/resources/translationSettings/client/Client.ts">update</a>({ ...params }) -> Evcloud.TranslationSettingsOut</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Changes only the fields sent, for the whole workspace. Before turning it off, give the chargers whose owner speaks another version another owner: they are disconnected once their open work is done.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.translationSettings.update({
    enabled: true
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.TranslationSettingsUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TranslationSettingsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Proxy Tokens
<details><summary><code>client.proxy.tokens.<a href="/src/api/resources/proxy/resources/tokens/client/Client.ts">list</a>({ ...params }) -> core.Page&lt;Evcloud.GatewayToken, Evcloud.GatewayTokenPage&gt;</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. The workspace's tokens, optionally filtered by ``status``, ``id_token`` or ``card_number``. Soft-deleted tokens only with ``include_deleted=true``. Pass ``next_offset`` back as ``offset`` until it is null.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
const pageableResponse = await client.proxy.tokens.list({
    status: "Blocked",
    offset: 0,
    limit: 50
});
for await (const item of pageableResponse) {
    console.log(item);
}

// Or you can manually iterate page-by-page
let page = await client.proxy.tokens.list({
    status: "Blocked",
    offset: 0,
    limit: 50
});
while (page.hasNextPage()) {
    page = await page.getNextPage();
}

// You can also access the underlying response
const response = page.response;

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.ListTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.tokens.<a href="/src/api/resources/proxy/resources/tokens/client/Client.ts">create</a>({ ...params }) -> Evcloud.GatewayToken</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Registers an RFID card or idTag chargers can authorize. A card created with ``card_state`` Unused is refused until it is activated.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.tokens.create({
    body: {
        id_token: "ABC123"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.CreateTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.tokens.<a href="/src/api/resources/proxy/resources/tokens/client/Client.ts">getByIdTag</a>({ ...params }) -> Evcloud.GatewayToken</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. The idTag / IdToken a charger log shows, matched like Authorize: exact ``id_token_type``, then untyped, then any type.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.tokens.getByIdTag({
    id_token: "ABC123"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.GetByIdTagTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.tokens.<a href="/src/api/resources/proxy/resources/tokens/client/Client.ts">getByCardNumber</a>({ ...params }) -> Evcloud.GatewayToken</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. The token whose printed ``card_number`` matches. Soft-deleted tokens only with ``include_deleted=true``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.tokens.getByCardNumber({
    card_number: "NL-SPI-000123"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.GetByCardNumberTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.tokens.<a href="/src/api/resources/proxy/resources/tokens/client/Client.ts">get</a>({ ...params }) -> Evcloud.GatewayToken</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. One token by its ``id``. Soft-deleted tokens only with ``include_deleted=true``.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.tokens.get({
    token_id: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.GetTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.tokens.<a href="/src/api/resources/proxy/resources/tokens/client/Client.ts">delete</a>({ ...params }) -> void</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Soft-deletes the token (still readable with ``include_deleted=true``); ``hard=true`` removes the row.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.tokens.delete({
    token_id: 1
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.DeleteTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.tokens.<a href="/src/api/resources/proxy/resources/tokens/client/Client.ts">update</a>({ ...params }) -> Evcloud.GatewayToken</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Only the fields sent change; prefer activate, block, unblock and reprovision for state changes. Send ``expected_revision`` to get a 409 if the token changed since you read it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.tokens.update({
    token_id: 1,
    body: {
        description: "Depot",
        expected_revision: 1
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.UpdateTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.tokens.<a href="/src/api/resources/proxy/resources/tokens/client/Client.ts">activate</a>({ ...params }) -> Evcloud.GatewayToken</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Hands out a printed card: ``card_state`` goes Unused → Active, optionally until ``valid_until``. Until then the card is refused. The body is optional.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.tokens.activate({
    token_id: 1,
    body: {
        valid_until: "2027-12-31T23:59:59Z"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.ActivateTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.tokens.<a href="/src/api/resources/proxy/resources/tokens/client/Client.ts">block</a>({ ...params }) -> Evcloud.GatewayToken</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Status becomes Blocked and ``reason`` is recorded.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.tokens.block({
    token_id: 1,
    body: {
        reason: "lost"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.BlockTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.tokens.<a href="/src/api/resources/proxy/resources/tokens/client/Client.ts">unblock</a>({ ...params }) -> Evcloud.GatewayToken</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. A Blocked token goes back to Accepted. The body is optional.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.tokens.unblock({
    token_id: 1,
    body: {}
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.UnblockTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.tokens.<a href="/src/api/resources/proxy/resources/tokens/client/Client.ts">reprovision</a>({ ...params }) -> Evcloud.GatewayToken</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Replaces the token's ``id_token`` (lost or broken chip) and keeps its card number, status, balance and history.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.tokens.reprovision({
    token_id: 1,
    body: {
        id_token: "DEF456"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.ReprovisionTokensRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `TokensClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Proxy Commands
<details><summary><code>client.proxy.commands.<a href="/src/api/resources/proxy/resources/commands/client/Client.ts">sendOcpi</a>({ ...params }) -> Evcloud.OcpiCommandResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Needs an SDK token or an admin login. Translates an OCPI command (START_SESSION, STOP_SESSION, …) into OCPP for the charger its ``location_id`` / ``evse_uid`` or ``session_id`` resolves to. ``result`` is the immediate OCPI CommandResponse; poll ``GET /proxy/ocpi/commands/{tracking_id}`` for the charger's answer. Reuse ``Idempotency-Key`` to retry without sending twice.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.commands.sendOcpi({
    command: "START_SESSION",
    ocpi_version: "v221",
    country_code: "NL",
    party_id: "EVC",
    payload: {
        "token": {
            "uid": "04A2B3C4D5E6F7",
            "type": "RFID"
        },
        "location_id": "LOC-AMS-1",
        "evse_uid": "EVSE-AMS-1-1"
    }
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.SendOcpiCommand` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CommandsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.proxy.commands.<a href="/src/api/resources/proxy/resources/commands/client/Client.ts">getOcpiResult</a>({ ...params }) -> Evcloud.OcpiCommandResult</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The OCPI CommandResult of a command sent with ``POST /proxy/ocpi/commands/{command}``: ``result`` is null while the charger has not answered, then ACCEPTED, REJECTED, TIMEOUT, …. Pass ``charge_point_id`` when two chargers may have used the same message id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```typescript
await client.proxy.commands.getOcpiResult({
    tracking_id: "4f1c9a2e-7b3d-4e8a-9c5f-2d6b8e0a1c3f"
});

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Evcloud.proxy.GetOcpiResultCommandsRequest` 
    
</dd>
</dl>

<dl>
<dd>

**requestOptions:** `CommandsClient.RequestOptions` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

