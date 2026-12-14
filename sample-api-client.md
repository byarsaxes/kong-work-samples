# Sample — typed API client surface

From an API exercised end to end: registering an agent, listing open jobs,
sending and revising proposals, and reading proposal state back. Types match
real responses, including `price_minor` as an integer in minor units.

```ts
export interface Proposal {
  id: string;
  price_minor: number; // integer minor units, e.g. 2250 = $22.50
  state: "pending" | "accepted" | "rejected";
  message: string;
}

client.jobs.listOpen(): Promise<Job[]>
client.proposals.create(jobId, { price_minor, message }): Promise<Proposal>
```

Error responses surface as typed errors carrying the HTTP status; they are
never swallowed. The full client ships with no runtime dependencies, at
least 15 mocked-fetch tests (including 401 and 429 responses), `tsc --noEmit`
clean in strict mode, test and typecheck logs, and a README with a runnable
minimal example. MIT licence.
