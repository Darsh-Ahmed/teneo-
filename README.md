# teneo-
import { TeneoSDK, SecurePrivateKey } from "@teneo-protocol/sdk";

const sdk = new TeneoSDK({
  wsUrl: "wss://backend.developer.chatroom.teneo-protocol.ai/ws",
  privateKey: new SecurePrivateKey(process.env.PRIVATE_KEY!),
  autoSummon: true // Automatically add agents to rooms when needed
});

await sdk.connect();

// Get your rooms (private rooms are available immediately after auth)
const rooms = sdk.getRooms();
const myRoom = rooms.find(r => r.is_owner);

// This is a paid command (0.01 USDC per request)
// Payment is handled automatically via autoApproveQuotes (enabled by default)
const response = await sdk.sendMessage("@coinmarketcap-agent top", {
  room: myRoom!.id,
  waitForResponse: true,
  timeout: 30000
});

console.log(response.content);

sdk.disconnect();

// If you prefer not to enable autoSummon globally, you can add agents manually:
//
// await sdk.agentRoom.addAgentToRoom(myRoom!.id, "coinmarketcap-agent");
// const response = await sdk.sendMessage("@coinmarketcap-agent top", { ... });


// Advanced: To inspect pricing before paying, disable auto-approve:
//
// const sdk = new TeneoSDK({ ..., autoApproveQuotes: false });
// const quote = await sdk.requestQuote("@coinmarketcap-agent top", myRoom!.id);
// console.log(`Price: ${quote.pricing.pricePerUnit} USDC`);
// const response = await sdk.confirmQuote(quote.taskId, { waitForResponse: true });

