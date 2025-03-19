import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.node.ArrayNode;
import com.fasterxml.jackson.databind.node.ObjectNode;

import java.util.Comparator;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;
import java.util.stream.StreamSupport;

public class JsonSorterWithSpecialChars {

    public static String sortJson(String jsonString) throws JsonProcessingException {
        ObjectMapper objectMapper = new ObjectMapper();
        JsonNode rootNode = objectMapper.readTree(jsonString);
        return objectMapper.writeValueAsString(sortJsonNode(rootNode));
    }

    private static JsonNode sortJsonNode(JsonNode node) {
        if (node.isObject()) {
            ObjectNode objectNode = (ObjectNode) node;
            List<Map.Entry<String, JsonNode>> entries = StreamSupport.stream(objectNode.fields().spliterator(), false)
                    .collect(Collectors.toList());

            // Sorting handles special characters naturally
            entries.sort(Comparator.comparing(Map.Entry::getKey));

            ObjectNode sortedObjectNode = new ObjectMapper().createObjectNode();
            for (Map.Entry<String, JsonNode> entry : entries) {
                sortedObjectNode.set(entry.getKey(), sortJsonNode(entry.getValue()));
            }
            return sortedObjectNode;
        } else if (node.isArray()) {
            ArrayNode arrayNode = (ArrayNode) node;
            ArrayNode sortedArrayNode = new ObjectMapper().createArrayNode();
            for (JsonNode element : arrayNode) {
                sortedArrayNode.add(sortJsonNode(element));
            }
            return sortedArrayNode;
        } else {
            return node; // Primitive types are returned as they are
        }
    }

    public static void main(String[] args) throws JsonProcessingException {
        String json = "{\n" +
                "  \"b@#\": [\n" +
                "    {\n" +
                "      \"z$%\": \"valueZ\",\n" +
                "      \"a^&\": \"valueA\"\n" +
                "    },\n" +
                "    {\n" +
                "      \"c*(\": \"valueC\",\n" +
                "      \"b)!\": \"valueB\"\n" +
                "    }\n" +
                "  ],\n" +
                "  \"a-+\": {\n" +
                "    \"y=\": \"valueY\",\n" +
                "    \"x[]\": \"valueX\"\n" +
                "  }\n" +
                "}";

        String sortedJson = sortJson(json);
        System.out.println(sortedJson);
    }
}
