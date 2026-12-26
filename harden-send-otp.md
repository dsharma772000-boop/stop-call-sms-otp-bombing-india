# Hardening a "Send OTP" endpoint

An endpoint that texts a code to any number has to work before login, so anyone can call it. Scripts can use it to flood a stranger's phone, and you pay for the messages.

![Limits to combine on a Send OTP endpoint](otp-limits.png)

## Checklist

- [ ] Cooldown per phone number, for example one message every 60 seconds
- [ ] Hourly and daily cap per phone number
- [ ] Cap per IP address or network
- [ ] Cap per session or device
- [ ] Global daily cap with an alert
- [ ] All limits enforced on the server, not only in the interface
- [ ] Numbers converted to E.164 format before they are counted
- [ ] Numbers stored as a keyed hash (HMAC), not a plain hash
- [ ] Same response whether or not the number has an account

The numbers are starting points. Tune them against your own traffic.

## Read more

- [Full article with a Redis example](https://dev.to/protectmynumber/your-send-otp-endpoint-can-be-used-to-harass-strangers-here-is-how-to-harden-it-3cmf)
- [OWASP API4:2023 Unrestricted Resource Consumption](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/)
- What victims see, and how they can cope: [SMS bomber protection](https://protectmynumber.in/sms-bomber-protection.html)
