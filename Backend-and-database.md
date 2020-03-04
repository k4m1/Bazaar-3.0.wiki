## Custom Seeding Algorytmn

    CARD_LIMIT = 10000

    if Card.count != CARD_LIMIT

    cards_json = JSON.parse(File.read(Rails.root.join('db', 'scryfall-oracle-cards.json')))


    card_cols = Card.column_names.reject {|ele| ele == 'id' || ele == 'created_at' || ele == 'updated_at'}

    cards_json.each do |card_datum|
        if card_datum['tcgplayer_id'].nil?
            next
        end
        card = Card.new

    card_cols.each do |key|

        if key == 'image_uris'
            if card_datum[key]
                card[key] = card_datum[key]['small']
            end

        else
            card[key] = card_datum[key]
        end
    end
    if card.image_uris
    card.save!
    else
        next
    end
    if card.id % CARD_LIMIT == 0
        p card.id
    end
    if card.id == CARD_LIMIT
        break
    end
    end

    end