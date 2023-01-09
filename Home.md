Welcome to the SampleProject wiki!
# meatのビューの作成

`
CREATE VIEW meat_view AS
SELECT
    meat_animal.name AS meat_animal_name,
    meat_part.name AS meat_part_name,
    meat_cooking.name AS meat_cooking_name,
    meat_cooking.country,
    meat_cooking.memo    
FROM
    meat_cooking
    LEFT JOIN meat_part
        ON meat_cooking.meat_part_id = meat_part.meat_part_id
    LEFT JOIN meat_animal
        ON meat_part.meat_animal_id = meat_animal.meat_animal_id
WHERE
	meat_animal.deleted_at IS NULL
AND
	meat_part.deleted_at IS NULL
AND
	meat_cooking.deleted_at IS NULL
; 
`
