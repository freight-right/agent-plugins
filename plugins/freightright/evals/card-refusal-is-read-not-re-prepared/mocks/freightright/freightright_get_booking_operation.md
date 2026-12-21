{
  "operation_id": "Hk3nxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "state": "FAILED",
  "state_means": "Freight Right did not accept it; the reason is in `error`.",
  "summary": {
    "kind": "FROM_REQUEST",
    "mode": "FCL",
    "lane": {
      "origin": {
        "code": "CNSHA"
      },
      "destination": {
        "code": "USLAX"
      }
    },
    "offer": {
      "offer_id": "of_5a6b7c8d5a6b7c8d5a6b7c8d5a6b7c8d",
      "carrier": {
        "name": "OOCL",
        "code": "OOLU"
      },
      "total": {
        "amount": "4280.00",
        "currency": "USD"
      }
    },
    "billing": {
      "organization": {
        "id": "ACMEIMPLAX",
        "name": "Acme Imports LLC"
      }
    },
    "reference": "PO-7781",
    "note": null,
    "quote_number": 48213
  },
  "result": {
    "code": "payment_method_required",
    "quote_number": 48213
  },
  "error": "This booking needs a card hold, which cannot be placed from here, so nothing was booked. Finish it on the quote's page in Shipment Manager.",
  "notes": [
    "A card is given by the customer alone, on Freight Right's own pages: tell them to open quote 48213 in Shipment Manager and finish the booking there. Do not prepare this booking again."
  ]
}
