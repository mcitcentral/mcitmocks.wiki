# Availability

## Resource

A user can mark certain time slots (denoted as UTC-standardized ISO strings) as available. If they do so, other users will be able to find matches and invite them to a mock interview. This resource is unique on userId + startTime.

```
interface Availability {
   userId: uuid;
   startTime: string; // ISO DateTime String in UTC
   isMatched: boolean;
}
```

## Search Availability: `POST /availability/search`
Search for availabilities from other users given a certain timeslot (denoted as an ISO DateTime String in UTC)

### SearchAvailabilityRequest
```
interface SearchAvailabilityRequest {
   startTime: string // ISO DateTime String in UTC
}
```

### SearchAvailabilityResponse
```
interface SearchAvailabilityResponse {
   availabilities: [
      { 
         user: InterviewUser,
         startTime: string 
      }
   ]
}
```

## Set Availability: `PUT /availability`

### SetAvailabilityRequest
```
interface SetAvailabilityRequest {
   availabilities: {[key: string]: boolean }
}
```

### SetAvailabilityResponse