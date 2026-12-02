# Adding code to the mobile app
## Making calls to the back-end (lib/axiosInstance.ts)
* One file that is pivotal when communicating with the back-end is **lib/axiosInstance.ts**
* It contains two Axios Instance Factories
   * **createAxiosInstanceToken(token)** → Creates an authenticated axios client with a Bearer token automatically added to all requests
   * **createAxiosInstance()** → Creates a basic unauthenticated axios client
* And also API Response Helpers
   * **handleApiResponse<T>()** → Extracts and returns just the data from API responses (type-safe)
   * **handleApiError()** → Standardized error handling that categorizes errors into:
        * Server errors (4xx/5xx responses)
        * Network errors (no response received)
        * Request configuration errors
## Example Usage
* The following code uses the library to the fullest:
```typescript
export const getUserById = async (token: string, userId: number): Promise<User> => {
  const axiosInstance = createAxiosInstanceToken(token);
  return axiosInstance
    .get(`/user/users/${userId}/`)
    .then(handleApiResponse)
    .catch(handleApiError); // handleApiError will throw, so this catches and rethrows
};
```
* This is an alternative (Not using everything):
```typescript
export const getUserById = async (token: string, userId: number): Promise<User> => {
  try {
    const axiosInstance = createAxiosInstanceToken(token);
    const response = await axiosInstance.get(`/user/users/${userId}/`);
    const data = handleApiResponse(response);
    return data;
  } catch (error) {
    console.error('Error getting user by ID:', error);
    throw error;
  }
};
```